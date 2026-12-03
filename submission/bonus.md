# Bonus Day 19 — Train C (v1 + "đêm giả") so với A và B

Kết quả lấy từ lần chạy trong `lab_day19_student.ipynb` (GPU T4, 15 epoch, imgsz 640, test niêm phong `85e9b4cd…`).

**Thiết lập.** C = D19-v1 + 27 khung `lam_toi`, làm tối từ các khung train ban ngày, nguồn `aug`, có khung cha, không tốn suất. Số khung thêm bằng đúng 27 khung pool thật mà B nhận. A, B, C cùng yolo26n, 15 epoch, imgsz 640, seed 0, đo trên cùng test niêm phong.

| Mô hình | mAP50 toàn test | mAP50 tối | recall tối | recall người tối |
|---|---|---|---|---|
| A · D19-v1 | 0,297 | 0,296 | 0,334 | 0,294 |
| B · v1 + 27 khung pool thật | 0,304 | 0,313 | 0,347 | 0,299 |
| C · v1 + 27 khung đêm giả | 0,293 | 0,300 | 0,343 | 0,303 |

**Kết quả.** So với A, C tăng recall người tối +0,009, nhỉnh hơn B (+0,005). Nhưng mAP50 lát tối của C chỉ tăng +0,004, trong khi B tăng +0,017. mAP50 toàn test của C còn giảm 0,004, trong khi B tăng 0,007. Cả B và C đều chưa đạt ngưỡng đã khoá (recall người tối +0,02). Các chênh lệch đều nhỏ hơn nhiều so với độ rộng khoảng tin cậy bootstrap theo phiên (khoảng 0,24, lát tối chỉ có 42 khung từ 10 phiên), và mỗi mô hình chỉ train một seed. Vì vậy **không kết luận được C tốt hơn hay kém hơn B**.

**Vì sao đêm giả không thay được đêm thật.** `lam_toi` chỉ hạ sáng toàn cục, ám xanh và thêm nhiễu lên cảnh ban ngày. Cảnh vẫn giữ kết cấu mặt đường, bóng nắng và người vẫn có đủ chi tiết. Đêm thật thì khác:
- Phần lớn khung tối đen. Vật thể hiện ra qua **nguồn sáng cục bộ**: đèn đường, đèn pha, đèn hậu. Có lóa, tương phản rất mạnh, ám vàng cam chứ không ám xanh.
- Người ban đêm thường nhỏ, mờ, nhòe, đứng trong vùng tối giữa các vùng sáng.
- Đêm thật đến từ **phiên mới**: nơi chốn, góc bay, mật độ người khác. Đêm giả chỉ lặp lại cảnh và nhãn của những phiên train đã có.

Vì vậy đêm giả giúp mô hình bớt nhạy với độ sáng thấp: C có recall chung và recall người tối nhỉnh hơn A, lại miễn phí. Nhưng nó không dạy được phân phối ảnh đêm thật: mAP50 tối của C thấp hơn B. B nhận 8 khung từ 4 phiên tối thật có đúng đặc điểm đó. **Kết luận:** dùng đêm giả làm tăng cường bổ sung cho train, không dùng thay ảnh đêm thật, và không đưa vào val/test (cổng nguồn chặn `aug`). Muốn khẳng định C hay B hơn, cần nhiều seed và thêm phiên tối độc lập trong test.
