# STUDIX 12 — PWA

Bản web cài đặt được như ứng dụng, chuyển đổi từ chức năng và dữ liệu trong workflow Android được cung cấp.

## Chạy thử
- Mở thư mục bằng VS Code và chạy Live Server; hoặc
- Đưa toàn bộ nội dung thư mục lên GitHub Pages / Netlify / Cloudflare Pages.
- PWA cần HTTPS (hoặc localhost) để cài đặt và dùng Service Worker.

## Cài lên điện thoại
- Android/Chrome: mở URL → menu trình duyệt hoặc nút **Cài ứng dụng** → Install.
- iPhone/Safari: Chia sẻ → Thêm vào Màn hình chính.

## Các phần có trong bản này
Trang chủ + đếm ngược tới 11/06/2027 07:30 (giờ VN), nhiệm vụ lặp theo ngày, lịch học, điểm danh, tiến độ ôn theo mục lục lớp 12, mục tiêu điểm, lộ trình gợi ý, trắc nghiệm hướng nghiệp cơ bản, tra cứu trường theo CSV, nguyện vọng, hồ sơ và sao lưu dữ liệu.

## Lưu trữ và giới hạn
Thông tin người dùng lưu cục bộ trên trình duyệt bằng localStorage; không tự đồng bộ giữa nhiều thiết bị. Service Worker cache giao diện và dữ liệu để mở offline sau lần tải đầu. Thông báo nền/đúng giờ phụ thuộc trình duyệt và hệ điều hành; không tương đương alarm manager của Android. Dữ liệu điểm chuẩn là dữ liệu được đưa trong tệp nguồn, cần kiểm tra lại với đề án tuyển sinh chính thức.
