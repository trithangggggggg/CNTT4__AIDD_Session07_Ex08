# Plan: Ghi thiết bị cần chuẩn bị

Spec áp dụng: `project/docs/specs/equipment-request.md`. Dự án là bản sao `project/` của `starter-booking-app`; không sửa spec trong lúc làm. Chỉ làm task sau khi cách kiểm của task trước đạt.

## Thứ tự task

| STT | Task | Thay đổi | Cách kiểm |
|---|---|---|---|
| 1 | Dữ liệu | Thêm cột `equipment TEXT NOT NULL DEFAULT '[]'` bằng migration tương thích ngược; giữ nguyên dữ liệu lịch cũ và biểu diễn thiết bị của lịch cũ là mảng rỗng. | Trước migration, lưu snapshot ID và các trường hiện có của mọi lịch. Chạy migration; xác nhận mọi ID/trường cũ khớp snapshot và `equipment` là `[]` cho lịch cũ. |
| 2 | API | Nhận, kiểm tra và lưu thiết bị khi đặt; trả thiết bị qua API; từ chối tên không nằm trong ba loại đã chốt; giữ thiết bị khi đổi giờ. | Gửi API đặt lịch có Micro và Máy chiếu; xác nhận phản hồi/GET trả theo thứ tự Máy chiếu, Micro. Gửi API với Tivi; xác nhận bị từ chối và không phát sinh lịch. Đổi giờ lịch hợp lệ và xác nhận thiết bị vẫn còn. |
| 3 | Màn hình | Thêm ba checkbox mặc định bỏ chọn; hiện dòng thiết bị theo thứ tự đã chốt trên thẻ; không hiện dòng khi danh sách rỗng. | Đặt lịch chọn Micro và Máy chiếu, lịch không chọn thiết bị, và đổi giờ lịch có thiết bị; kiểm tra giao diện theo ba tiêu chí tương ứng. |

## Duyệt và chỉnh plan trước khi viết code

Đã chỉnh task dữ liệu để dùng cột `equipment` có mặc định `[]` và so sánh snapshot ID/trường cũ trước-sau migration; chỉ kiểm tra ứng dụng khởi động không chứng minh dữ liệu cũ còn nguyên.

## Kết quả thực hiện

- Task 1 — **Đạt**: chụp ID và các trường cũ của 3 lịch, chạy migration, đối chiếu thấy các trường/ID không đổi và `equipment` là `[]` cho cả 3 lịch. Bản sao `project/` ban đầu chưa có `server/data.db`; `npm run show:bookings` đã khởi tạo dữ liệu mẫu trước khi chụp snapshot.
- Task 2 — **Đạt**: API trả thiết bị đã chuẩn hóa theo thứ tự `Máy chiếu, Micro`; tên `Tivi` bị từ chối với HTTP 400 và không tạo lịch; đổi giờ giữ nguyên thiết bị. `npm run show:bookings` xác nhận các lịch cũ vẫn còn với ID và trường ban đầu.
- Task 3 — Chưa làm; không thuộc hai task đầu được yêu cầu.
