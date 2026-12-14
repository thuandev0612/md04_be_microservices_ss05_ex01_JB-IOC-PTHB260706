# Bài 1 Session 05 – API Gateway và định tuyến tĩnh

Gateway nhận request ở cổng `8080`. Khi đường dẫn khớp `/api/v1/customers/**`, Gateway giữ nguyên đường dẫn và chuyển request sang Customer Service ở cổng `8081`. Địa chỉ đích được khai báo trong [application.properties](src/main/resources/application.properties).

## Chạy thử

1. Trong thư mục `baitap2session03`, chạy `.\start-postgres.ps1` bằng PowerShell để mở PostgreSQL 18, rồi chạy `CustomerServiceApplication` trong IntelliJ.
2. Mở thư mục `baitap1session05` bằng IntelliJ, chọn Gradle JVM là JDK 21 và chạy `ApiGatewayApplication`.
3. Gọi [GET /api/v1/customers/1 qua Gateway](http://localhost:8080/api/v1/customers/1). Nếu có khách hàng số 1 trong `customer_db`, kết quả là HTTP 200 với các trường `id`, `fullName` và `email`.

Nếu đang dùng database mới, gửi `POST http://localhost:8080/api/v1/customers/register` với body JSON dưới đây rồi dùng ID trả về để thử lệnh GET.

```json
{"fullName":"Nguyen Van An","email":"an@example.com","password":"Demo12345!"}
```
