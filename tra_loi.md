# Trả lời bài S05-N4

## 1. Số tệp phông tải về (thẻ Network, lọc Font, tắt bộ nhớ đệm)
- **Trang `index.html`:** [Điền số tệp] tệp
  - Tên các tệp: [Dán tên các tệp `.woff2` hiện trong cột Name]
- **Trang `dat-lich.html`:** [Điền số tệp] tệp
  - Tên các tệp: [Dán tên các tệp `.woff2` hiện trong cột Name]

*(Ghi chú: Số tệp không bằng số độ đậm vì Google Fonts chia mỗi phông theo bảng chữ như `latin`, `latin-ext`, `vietnamese`... và trình duyệt chỉ tải các bảng chữ trang thực sự dùng; mỗi tệp biến thiên có thể phủ nhiều độ đậm.)*

## 2. Kết quả Rendered Fonts (ngăn Computed)

| Phần tử | Rendered Fonts đo được | Ghi chú |
|---|---|---|
| `h1` của hai trang | Literata | Đúng theo thiết kế (`font-weight: 700`) |
| Liên kết "Đặt lịch đo" | Lexend | Đúng theo thiết kế (`font-weight: 500`) |
| Ô "Kiểu áo" | Lexend | Đúng theo thiết kế (`font-weight: 500`) |
| Nhãn "Họ tên" | Lexend | Đúng theo thiết kế (`font-weight: 500`) |
| Ô nhập "Họ tên" (`input`) | [Điền tên phông thực tế, ví dụ: Arial / Segoe UI / San Francisco] | Khác với nhãn vì các thẻ điều khiển biểu mẫu (`input`, `select`, `textarea`, `button`) không tự động kế thừa `font-family` từ `body`; trình duyệt vẽ chúng bằng phông mặc định của hệ thống. |