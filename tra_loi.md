# Bài C4: Quay lui mà giữ dòng của mình

## 1. Dựng repo luyện tập

Trong `C4/starter`, chạy:

```bash
node tao_repo.js
```

Kết quả:

```text
Đã dựng repo todo-c4:
96ea9bb Thêm hàm đánh dấu việc đã xong (4/4 test)
 M src/app.js
 M src/tasks.js
 M test/filters.test.js
```

## 2. Kiểm tra các tệp đã đổi và chạy test ban đầu

Trong `C4/todo-c4`, chạy các lệnh kiểm tra:

### `git status --short`

```text
 M src/app.js
 M src/tasks.js
 M test/filters.test.js
```

### `git diff`

- `git diff src/app.js` (phần của Nam): thêm 1 dòng `console.log('Cập nhật lúc', new Date().toLocaleString('vi-VN'));`.
- `git diff src/tasks.js` (phần agent sửa): đổi tên trường `due` thành `dueDate` ở cả 3 việc `T1`, `T2`, `T3`.
- `git diff test/filters.test.js` (phần agent sửa): đổi kết quả mong đợi ở test đầu tiên từ `'T1'` thành `''`.

### `npm test` (lúc chưa hoàn tác)

```text
> test
> node --test

✔ 09:00 ngày 07/12: chỉ T1 quá hạn (4.3136ms)
✖ 06:30 ngày 08/12: T1 và T2 quá hạn (1.3119ms)
✖ tiêu đề đếm việc quá hạn lúc 09:00 ngày 07/12 (4.8673ms)
✔ đánh dấu T2 đã xong, không đổi danh sách gốc (1.3321ms)
ℹ tests 4
ℹ suites 0
ℹ pass 2
ℹ fail 2
```

**Lý do không dùng `git restore .`:** `git restore .` sẽ hoàn tác toàn bộ các tệp đang sửa trong working tree, làm mất cả dòng `console.log` mà Nam chưa commit trong `src/app.js`. Vì vậy cần chỉ định đúng hai tệp do agent sửa để hoàn tác, và lần sau nên commit phần việc của mình trước khi giao việc cho agent để dễ quay lui bằng Git.

## 3. Hoàn tác phần agent sửa và commit dòng của Nam

Trong `C4/todo-c4`, chạy:

```bash
git restore src/tasks.js test/filters.test.js
git add src/app.js
git commit -m "In thời điểm cập nhật"
```

Kết quả khi commit:

```text
[main d136b59] In thời điểm cập nhật
 1 file changed, 1 insertion(+)
```

## 4. Kiểm tra kết quả

### `git log --oneline`

```text
d136b59 In thời điểm cập nhật
96ea9bb Thêm hàm đánh dấu việc đã xong (4/4 test)
```

### `git status --short`

Không in gì (working tree sạch).

### `npm test`

```text
> test
> node --test

✔ 09:00 ngày 07/12: chỉ T1 quá hạn (3.6533ms)
✔ 06:30 ngày 08/12: T1 và T2 quá hạn (0.3616ms)
✔ tiêu đề đếm việc quá hạn lúc 09:00 ngày 07/12 (3.383ms)
✔ đánh dấu T2 đã xong, không đổi danh sách gốc (1.1109ms)
ℹ tests 4
ℹ suites 0
ℹ pass 4
ℹ fail 0
```

### Tự kiểm trong thư mục `C4`: `node kiem_tra.js`

```text
Bài C4 - Quay lui mà giữ dòng của mình - kiểm repo todo-c4
  Đạt      Thư mục là một repo git
  Đạt      Commit gốc "Thêm hàm đánh dấu việc đã xong (4/4 test)" còn ở đầu lịch sử
  Đạt      Có đúng một commit mới sau commit gốc
  Đạt      Commit mới có thông điệp "In thời điểm cập nhật"
  Đạt      Commit mới chỉ đổi src/app.js
  Đạt      Dòng in thời điểm cập nhật của Nam nằm trong commit mới
  Đạt      src/tasks.js và test/filters.test.js đã về đúng bản của commit gốc
  Đạt      git status --short không in gì (working tree clean)
  Đạt      npm test: 4 test, 4 qua
Kết quả: 9/9 mục đạt
```
