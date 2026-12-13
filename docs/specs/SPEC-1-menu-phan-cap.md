# SPEC-1 — Menu phân cấp: gom các môn vào nhóm "Học kỳ 1"

- Task: DOAN-12
- Repo: ths-staticweb (GitHub Pages)
- Trạng thái: Draft

## Yêu cầu (lời người dùng)

> Phần menu hãy phân cấp ra. Các môn hiện tại hãy đưa vào menu cha (Học Kì 1)

## Hiện trạng

`scripts/generate_listings.py` (hàm `sidebar`) sinh menu phẳng trên mọi trang: Trang chủ, 7 môn, Thông tin.
Máy tính (> 1000px): cột trái, thu gọn được thành dải biểu tượng. Điện thoại/tablet (≤ 1000px): thanh
dưới cuộn ngang. Số trên huy hiệu do `js/site.js` điền từ `data/listings.js`.

## Thiết kế

- Nhóm lấy từ trường `term` sẵn có trong `data/menu.json`: các mục cùng `term` gom vào một menu cha có
  tên bằng giá trị đó ("Học kỳ 1"). Mục không có `term` (Thông tin) vẫn ở cấp ngoài. Học kỳ sau chỉ cần
  ghi `term` mới là có nhóm mới, không thêm trường nào.
- Thứ tự cấp ngoài: Trang chủ, rồi các nhóm và mục lẻ theo vị trí xuất hiện đầu tiên trong `menu.json`.
- Menu cha là một nút (`button`, `aria-expanded`, `aria-controls`) có biểu tượng, tên nhóm, huy hiệu số
  môn trong nhóm và mũi tên; danh sách môn con nằm ngay dưới.
- Máy tính: nhóm mở sẵn; bấm để đóng/mở, nhớ trạng thái trong `localStorage`. Trang đang xem là một môn
  trong nhóm thì nhóm luôn mở. Môn con thụt vào so với cấp ngoài.
- Máy tính, menu thu gọn (dải biểu tượng): bỏ chữ của nút nhóm, môn con vẫn hiện thành biểu tượng.
- Điện thoại/tablet: thanh dưới chỉ còn cấp ngoài (Trang chủ · Học kỳ 1 · Thông tin). Bấm "Học kỳ 1"
  mở bảng nổi phía trên thanh, liệt kê các môn (biểu tượng, tên đầy đủ, số tài liệu). Bấm ra ngoài, bấm lại
  nút hoặc nhấn Esc thì đóng. Trang đang là một môn trong nhóm thì nút nhóm được tô như mục đang chọn.
- Trên điện thoại, nút nhóm luôn bắt đầu với `aria-expanded="false"` và bỏ qua trạng thái đã lưu của máy
  tính. Đổi cỡ màn hình qua mốc 1000px thì bảng nổi đóng và nút nhóm lấy lại trạng thái của chế độ mới.
- Tránh nháy khi tải trang: script nhỏ trong `<head>` (cùng chỗ đang đọc `ths-nav`) đọc danh sách nhóm
  đã đóng và gắn lên `<html>`; CSS dựa vào đó ẩn danh sách ngay từ đầu (trừ nhóm chứa trang đang xem).
- Không có JS: máy tính vẫn thấy nhóm mở sẵn với đủ link; điện thoại không bật bảng nổi lúc tải trang.
- Thêm `docs` vào danh sách thư mục bỏ qua của script để thư mục spec này không bị coi là một môn.
- Cột menu trên máy tính rộng 256px thay vì 236px để tên môn con (đã thụt vào) không bị ngắt quá nhiều
  dòng; phần nội dung bên phải hẹp đi tương ứng.
- `css/site.css` được gắn số phiên bản (`?v=<hash>`) như `js/site.js`, để trình duyệt không dùng CSS cũ
  với HTML mới (menu sẽ vỡ nếu thiếu CSS nhóm).
- Không đổi: nội dung trang chủ (thẻ môn, thống kê), nội dung trang danh sách từng môn, `listings.js`, llms.txt.

## Luồng chạy

```mermaid
flowchart TD
  A[menu.json items] --> B{có term?}
  B -- có --> C[gom vào nhóm theo term]
  B -- không --> D[mục lẻ cấp ngoài]
  C --> E[sidebar: Trang chủ, nhóm, mục lẻ theo thứ tự menu.json]
  D --> E
  E --> F{màn hình > 1000px?}
  F -- có --> G[cột trái: nhóm mở sẵn, bấm để đóng/mở, nhớ localStorage]
  F -- không --> H[thanh dưới: 3 mục cấp ngoài]
  H --> I[bấm nhóm: bảng nổi danh sách môn]
  I --> J[bấm ngoài / Esc / bấm lại: đóng]
  G --> K[site.js điền huy hiệu: số môn của nhóm, số tài liệu từng môn]
  I --> K
```

## Tiêu chí chấp nhận

- AC-1-1: Trên mọi trang sinh ra, menu cấp ngoài là Trang chủ, "Học kỳ 1", "Thông tin"; 7 môn hiện tại
  nằm trong nhóm "Học kỳ 1" theo thứ tự cũ, đủ link đúng.
- AC-1-2: Máy tính (> 1000px): nhóm mở sẵn, môn con thụt vào; bấm nút nhóm đóng/mở và cập nhật
  `aria-expanded`; tải lại trang giữ trạng thái; trang của một môn trong nhóm luôn thấy nhóm mở và môn đó
  được tô.
- AC-1-3: Máy tính menu thu gọn: không tràn, môn con vẫn bấm được dưới dạng biểu tượng.
- AC-1-4: ≤ 1000px: thanh dưới có 3 mục không cần cuộn ngang ở 375px; bấm "Học kỳ 1" hiện bảng nổi đủ
  7 môn, không tràn màn hình; bấm ngoài, bấm lại nút nhóm hoặc Esc thì đóng; trên trang một môn, nút nhóm
  được tô. Nút nhóm trên điện thoại bắt đầu ở `aria-expanded="false"`; đổi cỡ qua 1000px thì bảng nổi đóng.
- AC-1-5: Huy hiệu: nút nhóm hiện số môn trong nhóm (7), mỗi môn hiện số tài liệu như trước, Trang chủ
  như trước.
- AC-1-6: Bàn phím: Tab tới được nút nhóm và các môn; Enter/Space đóng mở; nút có `aria-expanded`.
- AC-1-7: Không có lỗi console; trang chủ và trang môn ngoài menu không đổi; thư mục `docs/` không
  thành một môn.
- AC-1-8: Nhóm đã đóng trên máy tính không nháy mở khi tải lại trang (ẩn ngay từ HTML/CSS ban đầu); tắt JS
  thì máy tính vẫn thấy nhóm mở với đủ link.

## Rủi ro

- Thấp: `localStorage` bị chặn (chế độ riêng tư) thì nhóm mặc định mở, không lỗi.
- Thấp: bảng nổi trên thanh dưới có thể che nội dung khi mở; chỉ mở khi người dùng bấm và đóng dễ.
- Thấp: nhóm gom theo `term`, chưa theo năm học; khi có "Học kỳ 1" của năm học khác cần thêm năm học
  vào khoá nhóm.

## Câu hỏi mở

- Không có. Tên nhóm lấy đúng chữ "Học kỳ 1" đang dùng trong `menu.json`.
