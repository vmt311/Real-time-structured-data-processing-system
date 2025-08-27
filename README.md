# Real-time structured data processing system

Hệ thống mô phỏng dữ liệu giao thông theo thời gian thực.

**Kafka** đảm nhận vai trò stream dữ liệu.
**Spark** đảm nhận vai trò xử lý dữ liệu và đưa lên **aws s3**.
Tạo mới crawler trên **aws glue** để chuyển đổi raw data thành các tables.
Sử dụng **aws athena** và **power bi** để trực quan hóa và phân tích dữ liệu.

Để chương trình hoạt động cần tạo file jobs/config.py:
```
configuration = {
    "AWS_ACCESS_KEY": "",
    "AWS_SECRET_KEY": "",
}
```
Cần lấy key từ AWS S3

***
### Sơ đồ kiến trúc:
![Sơ đồ kiến trúc](./img/system_architecture.png)
### AWS S3:
![Các thư mục được tạo trên aws s3](./img/awss3.png)
### AWS Glue:
![Các tables trên aws glue](./img/awsglue.png)
### cài đặt ODBC athena:
![Cài đặt ODBC athena](./img/ODBCathena.png)
### Power BI Desktop:
![Giao diện Power BI](./img/PowerBIDesktop.png)
![Model View](./img/model_view.png)