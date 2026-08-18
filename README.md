# Báo cáo công việc hàng tuần — Vầng Trăng Khuyết

Web tĩnh liệt kê nhiệm vụ hàng tuần kèm link sản phẩm. Chỉ có 2 file, không JavaScript.

```
index.html         # Nội dung báo cáo — sửa trực tiếp ở đây
assets/style.css   # Giao diện
```

## Thêm nhiệm vụ

Mở `index.html`, chép thêm một khối `<li>` vào trong `<ol>`:

```html
<li>
  <p class="task">Tên nhiệm vụ</p>
  <p class="link"><a href="https://link-san-pham" target="_blank" rel="noopener">Tên hiển thị của link</a></p>
  <p class="note">Nội dung ghi chú</p>
</li>
```

Mỗi nhiệm vụ là một khung với 3 trường cố định: **Nhiệm vụ**, **Link đính kèm**, **Ghi chú**.
Nhãn của từng trường tự hiện, không cần gõ. Nhiệm vụ không có link thì bỏ dòng `class="link"`,
không có ghi chú thì bỏ dòng `class="note"`. Số thứ tự tự đánh.

## Thêm tuần mới

Chép thêm một khối `<section>` và đặt **lên trên** khối tuần cũ:

```html
<section>
  <h2>Tuần 35 <span>24/08 – 30/08/2026</span></h2>
  <ol>
    <li>
      <p>Tên nhiệm vụ</p>
      <a href="https://..." target="_blank" rel="noopener">Link</a>
    </li>
  </ol>
</section>
```

## Đưa lên GitHub Pages

```bash
git init && git add . && git commit -m "Bao cao cong viec hang tuan" && git branch -M main
```

Rồi `git remote add origin <URL repo>` + `git push -u origin main`. Vào repo trên GitHub →
**Settings** → **Pages** → chọn branch `main`, thư mục `/ (root)` → **Save**.

Web sẽ chạy ở `https://<tài-khoản>.github.io/<tên-repo>/`.
