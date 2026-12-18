# Trả lời bài N3

1. **`h1, h2`**: 4 phần tử (1 `h1`, 3 `h2`). Không dùng `body` hay `*` vì sẽ đổi cả danh sách, liên kết, chân trang.
2. **`.schedule > li`**: 4 phần tử (mốc giờ). Không dùng `li` (12 phần tử) vì sẽ đổi cả danh sách giải thưởng và lưu ý.
3. **`.schedule > li > ul > li`**: 4 phần tử (các trận). Không dùng `.schedule li` (8 phần tử) vì sẽ khớp cả mốc giờ.

Kiểm ở ngăn Computed:

| Phần tử | Kiểu tính toán |
|---|---|
| "7 giờ 30: Kéo co" | `font-weight: 700`, `color: rgb(27, 79, 114)` |
| "Tổ 1 gặp Tổ 2" | `font-weight: 400`, `color: rgb(61, 61, 61)` |
| "Đội nhất kéo co..." | `font-weight: 400`, `color: rgb(0, 0, 0)` |