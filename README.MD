# Bài tập 4: Phân tích và sửa lỗi Lost Log khi Logstash nghẽn

## 1. Phân tích vấn đề & Giải pháp
- **Vấn đề:** Gọi trực tiếp `LogstashTcpSocketAppender` không qua hàng đợi bất đồng bộ khiến thao tác ghi TCP chạy đồng bộ trên luồng nghiệp vụ của Spring Boot. Khi lưu lượng đạt `10.000` dòng log/s và Logstash chậm hoặc nghẽn, luồng ứng dụng bị block, tăng độ trễ, gây timeout và gián đoạn hệ thống chính.
- **Giải pháp:** Bọc `LOGSTASH` appender bên trong `ch.qos.logback.classic.AsyncAppender` trong `logback-spring.xml` để các luồng nghiệp vụ chỉ đẩy sự kiện vào hàng đợi trong bộ nhớ, còn luồng nền riêng thực hiện gửi log tới `logstash:5000`.

## 2. Cấu trúc thư mục nộp bài
- `logback-spring.xml`: File cấu hình Logback đã bọc `LogstashTcpSocketAppender` bằng `AsyncAppender`.
- `notes-or-screenshots/`: Ghi chú phân tích hoặc ảnh chụp minh chứng cấu hình và luồng log bất đồng bộ.

## 3. Các tham số chính trong `logback-spring.xml`
- `queueSize` (`8192`): Sức chứa tối đa của hàng đợi log trong RAM.
- `discardingThreshold` (`0`): Không tự động bỏ log `INFO` theo ngưỡng mặc định `20%` khi hàng đợi đầy.
- `includeCallerData` (`false`): Không lấy thông tin caller (`class`, `method`, `line`) để giảm tải CPU khi traffic cao.
- `maxFlushTime` (`5000`): Thời gian chờ tối đa (ms) để đẩy nốt log trong hàng đợi khi ứng dụng dừng.