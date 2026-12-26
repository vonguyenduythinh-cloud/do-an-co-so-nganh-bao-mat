# Xây dựng quy trình phúc khảo điểm điện tử sử dụng chữ ký số và CA nội bộ

Đồ án cơ sở ngành, năm học 2026 - 2027.

## Mục tiêu
- Xây dựng CA nội bộ để cấp và thu hồi chứng thư số.
- Thiết kế quy trình phúc khảo điểm gồm sinh viên, giảng viên bộ môn và trưởng khoa.
- Kiểm thử khả năng phát hiện sửa đổi và giả mạo.

## Phạm vi
Mô hình thử nghiệm với dữ liệu giả định, dùng phần mềm có sẵn, không viết mã. CA tự tạo không có giá trị pháp lý.

## Công cụ
| Công cụ | Vai trò |
|---|---|
| XCA | Tạo Root CA, cấp và thu hồi chứng thư |
| LibreOffice Writer | Soạn đơn, tạo ô nhập liệu trên PDF |
| Adobe Acrobat Reader | Ký số và xác thực |
| HxD | Giả lập can thiệp vào file |

## Luồng xử lý
Sinh viên → Giảng viên bộ môn → Trưởng khoa → Sinh viên

## Thành viên
| Thành viên | Phụ trách |
|---|---|
| TV1 (nhóm trưởng) | Điều phối, thiết kế quy trình, tổng hợp báo cáo |
| TV2 | CA nội bộ với XCA |
| TV3 | Mẫu đơn phúc khảo |
| TV4 | Cài đặt tin cậy, ký số và xác thực |
| TV5 | Kiểm thử, minh chứng, tài liệu |

## Tiến độ
14 tuần, từ 26/12/2026 đến 10/04/2027 (nghỉ Tết 06/02 và 13/02).

- [Báo cáo tuần 1](bao-cao/tuan-01.md)
