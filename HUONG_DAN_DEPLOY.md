# Đưa e-magazine MONO lên domain của bạn

Repository dùng trong hướng dẫn là [vuhaodepxai/Emagazine](https://github.com/vuhaodepxai/Emagazine). Tên Worker trong gói là `mono-emagazine`.

## 1. Đưa bộ tệp lên GitHub

1. Trên Windows, bấm chuột phải vào ZIP, chọn **Extract All**. Mở thư mục đã giải nén đến khi thấy `public`, `wrangler.jsonc`, `README.md` và `HUONG_DAN_DEPLOY.md`.
2. Mở [trang repo](https://github.com/vuhaodepxai/Emagazine). Nếu repo trống, bấm **uploading an existing file**. Nếu repo đã có tệp, bấm **Add file → Upload files**.
3. Với repo mới, kéo cả bốn mục trên vào vùng upload. Nếu bạn đã tải bản web trước lên repo và đã chỉnh sửa, lần này chỉ cần kéo hai tệp Markdown để bổ sung tài liệu.
4. Bấm **Commit changes** để lưu vào nhánh `main`. Trong tab **Code**, kiểm tra bốn mục nằm ngay ở trang đầu và `index.html` nằm trong `public/`.

## 2. Chỉnh mô tả và link Figma

- **Đoạn mô tả ngắn cạnh repo** nằm ở khung **About** phía bên phải của tab **Code** trên máy tính. Bấm biểu tượng bánh răng, điền **Description** rồi **Save changes**. Gợi ý dùng câu “E-magazine về MONO, thiết kế bởi Vu Hao, dành cho máy tính và điện thoại.”
- **Link Figma bấm được ngay bên phải** có thể đặt ở ô **Website** trong cùng hộp thoại. Dán https://www.figma.com/design/L6doYgqdWoTC7jkZ4HzuXL/MONO vào ô đó. Khi có domain chạy thực tế, có thể đổi Website sang domain, còn link thiết kế vẫn ở README.
- **Mô tả dài dưới danh sách tệp** lấy từ [README.md](https://github.com/vuhaodepxai/Emagazine/blob/main/README.md). Mở tệp, bấm bút chì **Edit this file**, sửa nội dung hoặc URL trong ngoặc tròn của dòng “Mở bản thiết kế Figma”. Bấm **Commit changes** để lưu. Người xem cần quyền truy cập repo riêng tư và quyền xem file Figma tương ứng.
- **Nội dung xuất hiện trên website** nằm trong `public/index.html`. Nếu muốn người đọc trên domain cũng có thể mở Figma, thêm dòng sau vào bên trong thẻ `<footer>` rồi commit. Đây là lựa chọn riêng cho trang công khai.

```html
<p><a href="https://www.figma.com/design/L6doYgqdWoTC7jkZ4HzuXL/MONO">Xem thiết kế trên Figma</a></p>
```

## 3. Kết nối Cloudflare lần đầu

1. Vào Cloudflare Dashboard → **Workers & Pages → Create application → Connect GitHub**. Cấp quyền đọc repo **vuhaodepxai/Emagazine** cho ứng dụng Cloudflare khi được hỏi. Nếu danh sách thiếu repo, mở phần cấu hình ứng dụng GitHub và thêm repo này vào các repo được cấp quyền.
2. Chọn repo **Emagazine**. Đặt **Worker name** thành `mono-emagazine`, **Production branch** là `main`. Thư mục gốc dùng mặc định. Để trống **Build command**. Điền **Deploy command** là `npx wrangler deploy`.
3. Bấm **Deploy**. Theo dõi nhật ký tới khi thành công. Mở URL `workers.dev` mà dashboard cấp và thử trên máy tính, điện thoại. Kiểm tra ảnh MONO cầm hoa, chữ tiếng Việt, cảnh xé giấy và dòng “Made by Vu Hao”.

## 4. Gắn domain

Khi tên miền đã có vùng DNS đang hoạt động trong tài khoản Cloudflare, mở Worker **mono-emagazine → Settings → Domains & Routes → Add → Custom Domain**. Nhập hostname bạn muốn dùng rồi xác nhận. Ví dụ, nếu domain chính đang chạy website khác, có thể dùng tên miền phụ như `mono.tenmiencuaban.vn`. Đợi trạng thái kích hoạt rồi mở địa chỉ HTTPS. Nếu Cloudflare báo xung đột DNS, kiểm tra bản ghi đang phục vụ hostname đó trước khi thay đổi.

Quay lại GitHub → **About → Website**, điền địa chỉ vừa mở được. Giữ link Figma trong README để có cả website lẫn thiết kế.

## 5. Khi có bản mới

- Sửa chữ bằng cách mở `public/index.html` trên GitHub, bấm bút chì, sửa rồi commit.
- Thay ảnh bằng **Add file → Upload files** ngay trong `public/assets/`. Tên và phần mở rộng phải trùng với đường dẫn trong HTML.
- Sau khi commit trên nhánh production, mở **Workers & Pages → mono-emagazine → Deployments**. Kiểm tra lần triển khai mới nhất thành công và mở lại domain. Nếu cần khôi phục, có thể đưa nội dung phiên bản cũ trở lại bằng một commit mới.
- Đổi nội dung trong Figma cần được xuất và cập nhật thành tệp web tương ứng. Với poster Em Xinh, bản máy tính dùng `D07-figma.png`, bản điện thoại dùng `M07-figma.png`.

## Nếu trang chưa hiện đúng

| Dấu hiệu | Chỗ cần kiểm tra |
|---|---|
| Deploy báo thiếu config | Mở trang đầu repo, kiểm tra vị trí `wrangler.jsonc` và thư mục gốc Cloudflare đang dùng. |
| Trang đầu báo 404 | Kiểm tra `public/index.html` và giá trị `./public` trong cấu hình. |
| Tải được chữ nhưng thiếu ảnh | Kiểm tra thư mục `public/assets/` và chữ hoa, chữ thường trong tên ảnh. |
| Đã sửa nhưng domain vẫn là bản cũ | Kiểm tra nhánh và trạng thái deploy của commit mới. Khi thành công, thử Ctrl + F5. |

## Tài liệu chính thức

- [Upload tệp bằng trình duyệt trên GitHub](https://docs.github.com/en/repositories/working-with-files/managing-files/adding-a-file-to-a-repository)
- [Website tĩnh từ GitHub lên Workers](https://developers.cloudflare.com/workers/static-assets/migration-guides/github-pages-to-workers/)
- [Gắn custom domain cho Worker](https://developers.cloudflare.com/workers/configuration/routing/custom-domains/)

