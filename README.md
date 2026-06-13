# Line-Following Car with Bluetooth HC-05

## Giới thiệu

Dự án **Line-Following Car with Bluetooth HC-05** là mô hình xe dò line tự động sử dụng vi điều khiển **STM32F401RE** và thuật toán điều khiển **PD**. Xe có khả năng nhận biết và bám theo vạch line đen trên nền trắng, điều chỉnh tốc độ hai động cơ DC bằng PWM, đồng thời hỗ trợ điều khiển thủ công và giám sát dữ liệu thông qua module **Bluetooth HC-05**.

Hệ thống được xây dựng trong khuôn khổ môn học **Nhập môn Hệ thống Nhúng**, tập trung vào việc kết hợp các kiến thức về vi điều khiển, cảm biến, PWM, UART, điều khiển động cơ, truyền thông Bluetooth và thuật toán điều khiển thời gian thực.

## Mục tiêu dự án

- Thiết kế và chế tạo mô hình xe dò line quy mô nhỏ.
- Sử dụng STM32F401RE làm bộ xử lý trung tâm.
- Đọc dữ liệu từ cụm cảm biến dò line hồng ngoại 5 mắt.
- Tính toán sai số vị trí của xe so với vạch line.
- Áp dụng thuật toán PD để điều chỉnh tốc độ hai động cơ.
- Điều khiển động cơ DC thông qua driver TB6612FNG.
- Tích hợp Bluetooth HC-05 để điều khiển thủ công và truyền dữ liệu giám sát.
- Kiểm thử xe trên sa bàn thực tế và đánh giá khả năng bám line.

## Tính năng chính

- Tự động bám line đen trên nền trắng.
- Điều khiển tốc độ hai động cơ bằng PWM.
- Điều khiển hướng quay động cơ qua driver TB6612FNG.
- Thuật toán PD giúp xe phản ứng nhanh và giảm dao động khi bám line.
- Xử lý trường hợp mất line bằng cách tìm lại line theo hướng phát hiện cuối cùng.
- Tự động dừng khi phát hiện toàn bộ 5 cảm biến đều nằm trên vạch đen.
- Điều khiển thủ công qua Bluetooth với các lệnh đơn giản.
- Gửi dữ liệu debug/telemetry về máy tính, bao gồm trạng thái cảm biến, PWM và encoder.
- Hỗ trợ nhiều chế độ hoạt động: Auto, Manual và Stop.

## Kiến trúc hệ thống

Luồng hoạt động tổng quát:

```text
Cảm biến dò line TCRT5000
        ↓
STM32F401RE
        ↓ PWM + GPIO
Driver động cơ TB6612FNG
        ↓
Động cơ DC N20 + bánh xe

Bluetooth HC-05
        ↕ UART
STM32F401RE
        ↕
Điện thoại / máy tính giám sát
```

Các khối chính:

| Khối | Vai trò |
|---|---|
| STM32F401RE | Bộ xử lý trung tâm, đọc cảm biến, tính toán PD và xuất PWM |
| Cảm biến dò line 5 mắt | Nhận biết vị trí vạch line so với thân xe |
| TB6612FNG | Driver cầu H kép điều khiển hai động cơ DC |
| Động cơ N20 DC Gear Motor | Tạo chuyển động cho xe |
| Bluetooth HC-05 | Nhận lệnh điều khiển và truyền dữ liệu giám sát |
| LM2596 | Hạ áp từ pin LiPo xuống 5V ổn định |
| Pin LiPo | Cấp nguồn chính cho hệ thống |

## Phần cứng sử dụng

- STM32F401RE Nucleo-64
- Cảm biến dò line hồng ngoại 5 mắt
- Driver động cơ TB6612FNG
- 2 động cơ N20 DC Gear Motor
- Module Bluetooth HC-05
- Module hạ áp LM2596
- Pin LiPo khoảng 11.1V – 11.5V
- Khung xe, bánh xe, dây nối và linh kiện phụ trợ

## Nguyên lý hoạt động

Xe sử dụng dãy cảm biến hồng ngoại để phân biệt vạch đen và nền trắng dựa trên mức phản xạ ánh sáng. Khi cảm biến phát hiện line, trạng thái cảm biến được đưa về STM32 để xử lý.

Dãy 5 cảm biến được quy ước theo vị trí:

```text
S1      S2      S3      S4      S5
Trái    Lệch    Giữa    Lệch    Phải
ngoài   trái            phải    ngoài
```

Vị trí tương ứng:

| Cảm biến | Vị trí quy ước |
|---|---|
| S1 | 0 |
| S2 | 1000 |
| S3 | 2000 |
| S4 | 3000 |
| S5 | 4000 |

Khi line nằm giữa xe, giá trị vị trí xấp xỉ `2000`. Nếu line lệch trái, vị trí nhỏ hơn `2000`; nếu line lệch phải, vị trí lớn hơn `2000`.

Sai số điều khiển được tính theo:

```text
error = position - LINE_CENTER_POS
```

Trong đó:

```text
LINE_CENTER_POS = 2000
```

Từ sai số này, bộ điều khiển PD tính toán giá trị hiệu chỉnh tốc độ cho hai bánh.

## Thuật toán PD

Thuật toán PD được sử dụng để điều khiển xe bám line ổn định hơn.

Công thức tổng quát:

```text
u = Kp * error + Kd * dError
```

Trong đó:

| Thành phần | Ý nghĩa |
|---|---|
| `error` | Sai số vị trí hiện tại |
| `dError` | Độ thay đổi sai số so với chu kỳ trước |
| `Kp` | Hệ số tỉ lệ |
| `Kd` | Hệ số vi phân |
| `u` | Giá trị hiệu chỉnh tốc độ |

Sau khi tính được `u`, tốc độ hai động cơ được điều chỉnh:

```text
leftSpeed  = baseSpeed + u
rightSpeed = baseSpeed - u
```

Ý nghĩa:

- Khi xe lệch khỏi line, hai bánh được điều chỉnh tốc độ khác nhau để xe quay lại tâm line.
- Thành phần P giúp xe phản ứng theo độ lệch hiện tại.
- Thành phần D giúp giảm dao động và hạn chế hiện tượng quay quá đà.

## Điều khiển động cơ

Hệ thống sử dụng driver **TB6612FNG** để điều khiển hai động cơ DC. Driver nhận tín hiệu:

- PWM để điều chỉnh tốc độ.
- IN1/IN2 để điều khiển chiều quay.
- STBY để bật/tắt tầng công suất.

Bảng trạng thái điều khiển một kênh động cơ:

| IN1 | IN2 | Trạng thái |
|---|---|---|
| 1 | 0 | Quay thuận |
| 0 | 1 | Quay ngược |
| 0 | 0 | Dừng tự do |
| 1 | 1 | Phanh điện |

Nếu giá trị PWM dương, động cơ quay thuận. Nếu PWM âm, chương trình đảo chiều động cơ và dùng trị tuyệt đối của PWM để điều khiển tốc độ.

## Cấu hình PWM

Hệ thống sử dụng timer của STM32F401RE để tạo PWM cho hai động cơ.

Theo thiết kế, PWM được cấu hình với:

```text
Timer clock = 84 MHz
Prescaler  = 3
ARR        = 999
```

Tần số PWM:

```text
fPWM = 84 MHz / ((3 + 1) * (999 + 1))
     = 21 kHz
```

Độ phân giải PWM:

```text
1000 mức, từ 0 đến 999
```

Hệ thống cũng sử dụng ngưỡng PWM tối thiểu để động cơ có đủ mô-men thắng ma sát ban đầu:

```text
PWM_MIN_RUN = 180
```

## Bluetooth HC-05

Bluetooth HC-05 được dùng để điều khiển xe và truyền dữ liệu giám sát. Module giao tiếp với STM32 thông qua UART.

Các lệnh Bluetooth:

| Lệnh | Chức năng |
|---|---|
| `U` | Chuyển sang chế độ tự động dò line |
| `M` | Chuyển sang chế độ điều khiển thủ công |
| `X` | Dừng xe / Stop |
| `W` | Tiến |
| `S` | Lùi |
| `A` | Rẽ trái |
| `D` | Rẽ phải |

Các chế độ hoạt động:

| Chế độ | Mô tả |
|---|---|
| Auto Mode | Xe tự động dò line bằng thuật toán PD |
| Manual Mode | Người dùng điều khiển xe thủ công qua Bluetooth |
| Stop Mode | Dừng khẩn cấp, ngắt điều khiển động cơ |

## Dữ liệu giám sát

Trong quá trình chạy, hệ thống có thể gửi dữ liệu về máy tính qua Bluetooth/UART để hỗ trợ debug và đánh giá hiệu năng.

Ví dụ định dạng gói tin:

```text
[AUTO REPORT] LeftPPS=[value] RightPPS=[value] Sensors=[B0 B1 B2 B3 B4]
```

Các thông tin giám sát gồm:

- Trạng thái 5 cảm biến line.
- Giá trị PWM hai động cơ.
- Xung encoder trái/phải.
- Trạng thái chế độ hoạt động.
- Điều kiện dừng khi gặp toàn bộ vạch đen.

## Xử lý mất line

Khi không cảm biến nào phát hiện line, xe không tiếp tục đi thẳng mất kiểm soát. Thay vào đó, hệ thống dựa vào biến `lastSeenSide` để xác định phía cuối cùng nhìn thấy line:

- Nếu line được thấy cuối ở bên trái → xe quay trái để tìm lại line.
- Nếu line được thấy cuối ở bên phải → xe quay phải để tìm lại line.
- Nếu chưa xác định được hướng → xe chạy chậm về phía trước.

Cơ chế này giúp xe khôi phục quỹ đạo tốt hơn khi line bị mờ, bị đứt hoặc xe lệch khỏi đường.

## Điều kiện dừng

Khi cả 5 cảm biến đều phát hiện màu đen:

```text
Sensors = [1 1 1 1 1]
```

hệ thống coi đây là vạch đích hoặc vùng đánh dấu đặc biệt. Khi đó STM32 gửi lệnh dừng/phanh động cơ thông qua TB6612FNG.

## Kết quả thực nghiệm

Sau khi lắp ráp và thử nghiệm, hệ thống đạt các kết quả chính:

- Nguồn cấp cho STM32, cảm biến, HC-05 và driver ổn định.
- 5 mắt cảm biến phản hồi đúng khi đi qua vùng trắng và vùng đen.
- Hai động cơ quay đúng chiều và thay đổi tốc độ theo PWM.
- Bluetooth nhận được lệnh chuyển chế độ và điều khiển thủ công.
- UART/debug gửi được dữ liệu cảm biến, PWM và xung encoder.
- Xe có khả năng bám line ổn định, phản ứng nhanh ở đoạn cong và tự động dừng tại vạch đích.

Thời gian chạy thử nghiệm thực tế:

| Lần chạy | Thời gian | Trạng thái |
|---|---:|---|
| 1 | 26.51 s | Tự động dừng tại vạch đích |
| 2 | 26.80 s | Tự động dừng tại vạch đích |
| 3 | 25.75 s | Tự động dừng tại vạch đích |
| Trung bình | 26.35 s | Tốc độ ổn định, bám line tốt |

## Hạn chế

- Xe có thể dao động quanh line nếu hệ số PD chưa phù hợp.
- Cảm biến có thể đọc sai nếu khoảng cách tới mặt đường chưa tối ưu hoặc ánh sáng môi trường thay đổi.
- Bluetooth có thể không ổn định nếu dây nối chưa chắc chắn hoặc baudrate chưa đúng.
- Hai động cơ có thể không đều do sai số cơ khí, cần bù PWM hoặc dùng encoder để điều khiển vòng kín.
- Xe vẫn cần được hiệu chỉnh theo từng loại sa bàn, mặt đường và tốc độ chạy.

## Hướng phát triển

- Tối ưu thuật toán PD để xe chạy nhanh và ổn định hơn.
- Sử dụng encoder để xây dựng điều khiển tốc độ vòng kín.
- Bổ sung cảm biến siêu âm hoặc IMU để tránh vật cản và ổn định hướng.
- Cải thiện cơ khí, giảm trọng lượng và tối ưu hệ thống nguồn.
- Phát triển ứng dụng điều khiển riêng trên điện thoại.
- Thay Bluetooth bằng ESP32/Wi-Fi để giám sát dữ liệu trực quan hơn.
- Mở rộng thành mô hình robot vận chuyển hàng hoặc AGV thu nhỏ.

## Mục tiêu học tập

Thông qua dự án, nhóm rèn luyện các kỹ năng quan trọng trong hệ thống nhúng:

- Cấu hình GPIO, Timer, PWM và UART trên STM32.
- Đọc và xử lý tín hiệu cảm biến.
- Điều khiển động cơ DC bằng driver cầu H.
- Thiết kế thuật toán điều khiển PD.
- Debug hệ thống qua Bluetooth/UART.
- Kiểm thử, hiệu chỉnh và đánh giá mô hình robot thực tế.
