# Phân tích lỗi: doanh thu theo khoảng ngày

## 1. Mảng cộng dồn và phép trừ hiện tại (ngày 3 đến 5)

Với `revenue = [42, 38, 51, 60, 75, 80, 47, 39, 55, 63]`, mảng cộng dồn đúng:

```text
prefix[0] = 0
prefix[1] = 42
prefix[2] = 80
prefix[3] = 131
prefix[4] = 191
prefix[5] = 266
prefix[6] = 346
prefix[7] = 393
prefix[8] = 432
prefix[9] = 487
prefix[10] = 550
```

Mã cũ với `first_day = 3`, `last_day = 5` thực hiện:

```python
prefix[last_day] - prefix[first_day]
= prefix[5] - prefix[3]
= 266 - 131
= 135
```

Nó trừ `prefix[5]` và `prefix[3]`, thực chất cộng **ngày 4 và ngày 5**: `60 + 75 = 135`. Ngày 3 (`51`) bị bỏ qua.

## 2. Đổi ngày sang vị trí

| Trên lịch | Đoạn `revenue[lo:hi]` | Phép trừ |
|---|---|---|
| ngày 3 đến 5 | `revenue[3 - 1 : 5]` = `revenue[2:5]` | `prefix[5] - prefix[2]` = `266 - 80 = 186` |
| ngày `first_day` đến `last_day` | `revenue[first_day - 1 : last_day]` | `prefix[last_day] - prefix[first_day - 1]` |

Công thức tổng quát của `period_total` sau khi sửa:

```python
return prefix[last_day] - prefix[first_day - 1]
```

Với ngày 3 đến 5, ba vị trí được tính là 2, 3, 4 tương ứng doanh thu `51 + 60 + 75 = 186`.

## 3. Khoảng một ngày

Khi `first_day == last_day == d`, mã cũ trừ:

```python
prefix[d] - prefix[d] = 0
```

Vì lấy cùng một phần tử, mọi khoảng một ngày đều ra 0. Sau khi sửa:

```python
prefix[d] - prefix[d - 1]
```

Ví dụ `period_total(prefix, 1, 1)` trừ `prefix[1] - prefix[0] = 42 - 0 = 42`, đúng doanh thu ngày 1. Tổng quát, `prefix[d] - prefix[d - 1]` là doanh thu đúng của ngày `d`.

## 4. Không truy cập ngoài mảng

Với `1 <= first_day <= last_day <= n`:

- `first_day - 1` nằm trong `0 .. n-1`.
- `last_day` nằm trong `1 .. n`.

`prefix` dài `n + 1`, có chỉ số hợp lệ `0 .. n`, nên cả `prefix[first_day - 1]` và `prefix[last_day]` đều nằm trong mảng. Khi `first_day = 1`, phần tử được dùng ở đầu trái là `prefix[0] = 0`; khi `last_day = n`, phần tử bên phải là `prefix[n]`.

## 5. Vì sao chậm

Dòng gây chậm nằm trong `answer_all`:

```python
for first_day, last_day in queries:
    prefix = build_prefix(revenue)
```

Mảng cộng dồn bị dựng lại cho **từng câu hỏi**. Với `n = 20.000` ngày và `q = 20.000` câu hỏi:

- Mã cũ thực hiện khoảng `20.000 × 20.000 = 400.000.000` phép cộng.
- Sau khi dựng `prefix` một lần ra ngoài vòng lặp, chỉ còn khoảng `20.000` phép cộng để dựng mảng; mỗi câu hỏi chỉ cần một phép trừ.

Vì vậy phải đưa `prefix = build_prefix(revenue)` ra trước vòng lặp của `answer_all`.

## 6. Khi dữ liệu thay đổi

Nếu doanh thu của một ngày bị sửa sau khi đã dựng `prefix`, mảng cộng dồn không còn khớp dữ liệu mới. Mọi câu trả lời cho khoảng có chứa ngày đó sẽ dùng giá trị cũ và bị sai (các câu hỏi cho khoảng không chứa ngày đó vẫn đúng). Muốn đúng, phải dựng lại `prefix` (hoặc cập nhật lại các phần tử từ ngày bị sửa về sau).

## 7. Độ phức tạp trước và sau khi sửa

- `build_prefix`: `O(n)` thời gian, `O(n)` bộ nhớ.
- `period_total`: `O(1)` — một phép trừ.
- `answer_all` **trước khi sửa**: dựng lại `prefix` cho mỗi câu hỏi nên tốn `O(n·q)` thời gian, bộ nhớ phụ `O(n)` cho prefix và `O(q)` cho list dòng trả lời.
- `answer_all` **sau khi sửa**: dựng prefix một lần `O(n)`, mỗi câu hỏi `O(1)`, tổng `O(n + q)` thời gian; bộ nhớ `O(n)` cho prefix và `O(q)` cho kết quả trả về.

## 8. Bộ dữ liệu thử

Với `revenue = [42, 38, 51, 60, 75, 80, 47, 39, 55, 63]`:

| Câu hỏi | Kết quả mong đợi (cộng tay) | Kết quả sau khi sửa |
|---|---|---|
| Một ngày đầu: `(1, 1)` | `Ngày 1 đến 1: 42 triệu đồng` | `['Ngày 1 đến 1: 42 triệu đồng']` |
| Một ngày cuối: `(10, 10)` | `Ngày 10 đến 10: 63 triệu đồng` | `['Ngày 10 đến 10: 63 triệu đồng']` |
| Cả kỳ: `(1, 10)` | `Ngày 1 đến 10: 550 triệu đồng` | `['Ngày 1 đến 10: 550 triệu đồng']` |
| Hai ngày liền nhau: `(3, 4)` | `51 + 60 = 111` → `Ngày 3 đến 4: 111 triệu đồng` | `['Ngày 3 đến 4: 111 triệu đồng']` |
| Danh sách câu hỏi rỗng `[]` | `[]` | `[]` |

Kết quả chạy sample đầy đủ:

```text
Ngày 1 đến 10: 550 triệu đồng
Ngày 3 đến 5: 186 triệu đồng
Ngày 7 đến 7: 47 triệu đồng
Ngày 1 đến 1: 42 triệu đồng
Ngày 10 đến 10: 63 triệu đồng
```

Sau khi sửa, `python doanh_thu_ngay.py` in đúng kết quả yêu cầu và `python -m pytest -q` cho kết quả **5 passed**, gồm kiểm tra 20.000 ngày và 20.000 câu hỏi trong 2 giây.
