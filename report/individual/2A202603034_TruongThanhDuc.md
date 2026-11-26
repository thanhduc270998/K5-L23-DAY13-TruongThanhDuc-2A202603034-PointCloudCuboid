# Báo cáo Day 13 — Trương Thành Đức, 2A202603034

## 1. Kết luận trước
- mã số:2A202603034 
- task `D13-2A202603034`
- 10 frame của bạn(pointcloud/s01f10.pcd, pointcloud/s01f38.pcd, pointcloud/s02f06.pcd, pointcloud/s02f35.pcd, pointcloud/s03f06.pcd, pointcloud/s03f46.pcd, pointcloud/s04f06.pcd, pointcloud/s04f24.pcd, pointcloud/s05f00.pcd, pointcloud/s05f31.pcd)
- hệ điều hành Windows, trình duyệt chrome, phiên bản CVAT (2.74.1). 
- tổng 62 cuboid, frame pointcloud/s01f38.pcd ít nhất và vì các xe ở xa khuất camera 2D và khó đánh; selfcheck còn 0/62 cờ; 
- Phần tự tin độ cao đáy hộp (đáy): Khá chắc chắn vì khi chỉnh trên hai khung chiếu Side và Front đều nhìn thấy rõ đường mặt phẳng mặt đường ngay dưới bánh xe, đồng thời kiểm lại được bằng số z_bottom và selfcheck.
- Phần khó , yếu: Kích thước và tâm hộp ở các vật xa (30–50 m) hoặc vật bị che khuất: Do điểm LiDAR ở xa rất thưa và thường chỉ phản xạ ở một mặt quay về phía cảm biến (không thấy mặt khuất phía sau), nên việc căn chiều dài/rộng dễ lệch hơn vật gần, phải ước lượng kết hợp Bảng 4.3.
* Cách sử dụng CVAT
- Đổi góc nhìn: Trong khung 3D lớn: giữ chuột trái kéo để xoay góc nhìn (kéo thẳng đứng 90° từ đỉnh xuống rồi lăn chuột thu nhỏ để nhìn toàn cảnh từ trên xuống); giữ chuột phải để dời cảnh (pan), lăn con lăn (hoặc các nút U/I/O/J/K/L) để phóng to/thu nhỏ, nháy đúp chỗ trống để về góc nhìn mặc định.
- Vẽ và chỉnh cuboid:
  + Chọn công cụ Cuboid bên trái → chọn nhãn Class → bấm Shape (không dùng Track) → đưa hộp tới cụm điểm vật thể và nháy đúp để đặt hộp (Q bật occluded, Ctrl+S lưu).
  + Nháy chọn hộp để chỉnh ở 3 khung nhỏ bên dưới: khung Top chỉnh tâm, chiều dài/rộng và kéo nút xanh xoay yaw; khung Side và Front chỉ dời lên xuống cho đáy chạm mặt đường và chỉnh chiều cao (tuyệt đối không xoay ở Side/Front).
-  Mũi tên hướng & xem trên camera:
  + Tích chọn Cuboid orientation trong mục Appearance (góc dưới phải) để hiện vạch đỏ ngắn (+X của hộp), kết hợp đổi xem 7 ảnh camera bên phải (biểu tượng bánh răng) nhằm căn vạch đỏ chỉ đúng về phía đầu xe/hướng đi.
  + Vì CVAT local không chiếu sẵn khung 3D lên ảnh 2D, sau khi bấm Save thì chạy python scripts/lab.py preview (hoặc sync) và mở thư mục work/xem/ để kiểm tra hình chiếu hộp trên cả 7 ảnh camera và bản đồ BEV.

## 2. Đọc frame (Bước 2)
Hai frame đọc kỹ. Ảnh: t1-s01f10-3d, t1-s01f10-top, t1-s01f38-3d, t1-s01f38-top (ảnh nhìn từ trên xuống, có đánh dấu phía trước, +x, +y).

| Frame | Phía trước xe ở cạnh nào của ảnh nhìn từ trên xuống; +x, +y chỉ về đâu | Mặt đường (phẳng/dốc; thấp hơn LiDAR ~ m) | Vật xa nhất đọc được (~ m) | Loại vật thấy | Vật phía sau / hai bên | Cụm chưa đọc được |
|---|---|---|---|---|---|---|
| s01f10 | -y | Thấp hơn LIDAR | xe bus ở phía trước bên phải | Car, Bus| 3 xe Car ở sau trái | |
| s01f38 | -y | Thấp hơn LIDAR | xe car ở phía trước bên phải | Car | 1 xe sát bên cạnh sau trái và 2 xe ở dưới| |

- 3 điều chỉ camera cho biết: (1) màu sắc xe / đèn phanh / đèn tín hiệu, (2) vạch sơn làn đường / vỉa hè, (3) xác nhận rõ loại xe hoặc đầu/đuôi ở các vật xa điểm thưa. (Không ghi biển số, chữ trên biển báo, tên đường).
- 3 điều chỉ LiDAR cho biết: (1) khoảng cách cụ thể tính bằng m, (2) kích thước hình học thực (dài/rộng/cao) và cao độ mặt đường (~1,7 m dưới LiDAR), (3) quan sát đồng thời 360° kể cả vùng góc mù giữa các camera.

Tám frame lướt:

| Frame | Phía trước ở cạnh nào của ảnh nhìn từ trên xuống | Điều lạ (nếu có) |
|---|---|---|
| s02f06 | -y | Có xe bus đứng chờ đèn đỏ phía sau gây bóng rộng|
| s02f35 | -y | có xe 2 bánh|
| s03f06 | -y | có nhiều xe sát nhau|
| s03f46 | -y | có xe 2 bánh |
| s04f06 | -y | |
| s04f24 | -y | có ngã tư |
| s05f00 | -y | |
| s05f31 | -y | có người ngồi phía chờ xe bus|

## 3. Ba cuboid có hướng dẫn (Bước 3)
Ảnh: `t2-a-car`, `t2-b-bus-truck`, `t2-c-ped-cyclist`.

| Vật | Frame, idx | Class | Mũi tên yaw đúng hướng? | Đáy chạm đường? | Đã kiểm Top/Side/Front + ảnh? | Kích thước trong bảng 4.3? |
|---|---|---|---|---|---|---|
| xe con gần | s01f10 , idx 1| car | có | có | đã kiểm tra | Có — 4,33 × 1,78 × 1,42 m (nằm trong khoảng Sedan: 3,8–5,0 × 1,70–1,90 × 1,40–1,60 m) |
| xe buýt hoặc xe tải | s01f10 , idx 4 | bus | có | có| đã kiểm tra | Gần khớp — 11,58 × 3,08 × 3,31 m (Dài, Cao trong khoảng Bus thường 10,0–12,5 × 3,00–3,50 m; Rộng vượt 2,50–2,60 m) |
| người đi bộ hoặc xe hai bánh | s02f06 , idx 5 | cyclist| có | có | đã kiểm tra | Gần khớp — 1,65 × 0,55 × 1,46 m (Dài, Rộng trong khoảng xe đạp 1,6–1,9 × 0,50–0,70 m; Cao thấp hơn 1,60–1,90 m của xe đạp, nằm trong ngưỡng xe máy 1,40–1,80 m) |


## 4. Bốn hiện tượng chất lượng (Bước 4)
Nguyên nhân ghi là **giả thuyết**. Frame mượn thì ghi rõ nguồn: task chung, hoặc MSSV của bạn cho mượn.

| Hiện tượng | Frame / tên ảnh / nguồn | Nguyên nhân (giả thuyết) | Thấy gì trên point cloud | Hệ quả khi gán (theo guideline) |
|---|---|---|---|---|
| 1. Bóng che | s02f06 / t4-1-bong-che.png / Bài Đang làm | Các tia laser bắn thấp xuống nửa dưới của chiếc xe buýt đã đập vào thân xe con đen đứng phía trước trước, nên không thể xuyên qua thân xe để tới xe buýt được → tạo thành vết khuyết hình bóng chiếc xe con ngay giữa thân dưới chiếc xe buýt (nhìn rõ nhất ở khung Side bên dưới) và mảng đen trống rỗng không có điểm nào phía sau lưng cả 2 xe buýt | Vùng tối hình quạt gần như trống điểm (0 điểm) phía sau vật chắn, trong khi hai bên cạnh ở cùng khoảng cách điểm vẫn dày (hoặc thân vật phía sau bị khuyết mảng điểm ở phần bị chắn) | có thể có sai số khi nội suy theo kích thước |
| 2. Thưa ở xa | s02f06 / t4-2-thua-o-xa.png / Bài Đang làm | Xe đứng ở tầm xa 30–50 m kể cả khi không có ai chắn trước mặt → các tia LiDAR loe rộng ra nên toàn bộ khu vực xa đó điểm đều thưa dần, trên thân xe chỉ còn vài vệt/vài chục điểm rời rạc | Xe ở tầm xa khoảng 30–50 m chỉ còn lưa thưa vài chục hoặc vài điểm rời rạc (chủ yếu ở mặt quay về LiDAR), không còn rõ đầy đủ 6 mặt | có thể có sai số khi nội suy theo kích thước |
| 3. Phản xạ thấp / ít điểm bất thường | s02f06 / t4-3-phan-xa-thap.png / Bài Đang làm | xe màu đen đứng gần (~8–10 m) ở s02f06 ít điểm/tối ở vùng kính và thân đen | Xe sơn màu đen / vùng kính đứng ở tầm gần (không bị chắn) nhưng trên mặt hướng về LiDAR có điểm tối (intensity thấp) và khuyết/ít điểm hơn hẳn so với vật sáng màu cùng tầm | có thể có sai số khi nội suy theo kích thước |
| 4. Điểm lạ | s02f06 / t4-4-diem-la.png / Bài Đang làm | Tia laser bị bật nảy qua bề mặt phản chiếu (mặt đường, kính hoặc thân kim loại) trước khi quay lại cảm biến, làm thời gian bay dài hơn thực tế nên LiDAR tính nhầm điểm nằm tụt sâu dưới mặt đất (tương tự ảnh ảo dưới gương) | rên s02f35 (phía sau bên trái ~29 m), thấy cụm khoảng 46 điểm nằm lơ lửng sâu dưới mặt đường ở z ≈ -13,5 m (thấp hơn mặt đường khoảng 11 m), tách rời khỏi mọi vật thể thật. | Không gán thành vật thể |

## 5. Số từ cuboid của tôi (Bước 5)
Lấy từ `submission/D13-2A202603034-bangA`; số điểm lấy từ cột `points_in` của `-tukiem.csv`. Mặt đường khoảng −1,7 m: z đáy lệch hơn 0,3 m là lơ lửng hoặc chìm.

| Cuboid (frame, idx, class) | z | h | z đáy = z − h/2 | dist_m | r = √(x²+y²+z²) | yaw_deg | Nhận xét (lơ lửng / chìm / chạm đường) |
|---|---|---|---|---|---|---|---|
| s03f06, 5, Car | -0,990 | 1,395 | -1,688 | 3,13 | 3,29 | 269,9° | Chạm đường |
| s04f06, 4, Car | -0,815 | 1,724	 | -1,677	| 15,09 | 15,12 | 266,8° | Chạm đường |
| s01f10, 4, Bus | -0,154 | 3,313 | -1,811 | 45,94 | 45,94 | 278,0° | Chạm đường |

- Gần nhất: Xe con tại frame s03f06, idx 5, có dist_m = 3,13 m, r = 3,29 m.
- Xa nhất: Xe buýt tại frame s01f10, idx 4, có dist_m = 45,94 m, r = 45,94 m.

* Mật độ theo khoảng cách (4 cuboid ở các `dist_m` khác nhau):

| Cuboid (frame, idx, class) | dist_m | Số điểm (`points_in`) |
|---|---|---|
| s03f06, 5, Car | 3,13 | 2213 |
| s05f00, 4, Car | 15,50 | 767 |
| s02f35, 3, Car | 23,05 | 280 |
| s01f38, 4, Car | 40,16 | 75 |

- Khoảng cách càng xa thì số điểm LiDAR thu được trên cuboid càng giảm. Trong ví dụ này, khi khoảng cách tăng từ 3,13 m lên 40,16 m (khoảng 12,8 lần), số điểm giảm từ 2213 xuống 75 (còn khoảng 3,4%).


## 6. Ý nghĩa của nhãn, cách dùng AI và điều còn chưa chắc
**(a) Ý nghĩa của nhãn đối với model:**
- Nhãn 3D phải đo bằng mét vì model cần học đúng vị trí và kích thước thật của vật trong không gian quanh xe để ước lượng khoảng cách và tránh va chạm, còn tọa độ pixel trên ảnh 2D bị thay đổi theo góc nhìn và khoảng cách nên không cho biết trực tiếp chiều sâu.
- Vật thưa điểm cần quy tắc riêng (chỉ vẽ khi thấy đủ khoảng 15–20% thể tích hoặc đủ cơ sở suy luận) để tránh đoán bừa gây nhiễu tọa độ, hướng và giữ dữ liệu nhất quán, không làm model học nhầm hay báo sai.

**(b) Cách dùng AI:**
- Công cụ: Gemini.
- Câu hỏi chính: Hỏi ý nghĩa các cột trong bảng A và phiếu tự kiểm (`z_bottom`, `yaw_deg`, `r`), lệnh Python đọc CSV để tra nhanh số liệu và gợi ý cách viết mục 6.
- Cách dùng kết quả: Chạy lệnh Python tự kiểm tra dữ liệu để điền mục 5, đồng thời đối chiếu lại với bài làm của mình và rà soát lại nội dung mục 6.

**(c) Điều còn chưa chắc và lỗi phát hiện sau hạn:**
- Còn chưa chắc chắn nhất ở các xe xa (tầm 30–50 m) và vật bị che khuất một phần, vì điểm LiDAR thưa và chỉ phản xạ rõ ở mặt quay về cảm biến nên chiều dài, chiều rộng và tâm hộp phải ước lượng thêm theo bảng 4.3, dễ có sai số hơn vật gần.
- Một vài xe ở khu vực đường hơi dốc hoặc nằm ngoài góc nhìn rõ của camera cũng có thể còn hơi lệch nhẹ ở đáy hộp hoặc khó phân biệt ranh giới giữa các class gần nhau.
- Lỗi phát hiện sau hạn: hiện chưa có.
