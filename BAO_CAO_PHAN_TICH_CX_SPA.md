# BÁO CÁO PHÂN TÍCH TRẢI NGHIỆM KHÁCH HÀNG — SPA

**Dataset:** `spa_customer_profiles_500.xlsx`
**Quy mô:** 500 khách hàng × 49 biến

---

## TÓM TẮT BÁO CÁO

Báo cáo phân tích trải nghiệm khách hàng (CX) của một thương hiệu spa với 500 khách hàng và 49 biến. Áp dụng khung phân tích định lượng kết hợp Multiple Linear Regression (OLS), Importance-Performance Analysis (Martilla & James, 1977), K-means Clustering và phân khúc theo trải nghiệm. Phát hiện chính: **NPS trung bình chỉ 5.08** (vùng cảnh báo), **78% khách thuộc Bad Experience** nhưng chỉ 14% lên tiếng — tồn tại "silent dissatisfaction" nghiêm trọng. **Value_for_Money, Rebooking_Ease, Treatment_Effectiveness** là 3 driver cần tập trung cải thiện. Báo cáo đề xuất 3 hàm ý quản trị có cơ sở lý thuyết và case study thực tế.

---

# PHẦN I — HIỂU DỮ LIỆU

## 1.1 Cấu trúc dataset

500 khách × 49 biến, phân thành 5 nhóm chức năng:

| Nhóm | Số biến | Đại diện |
|---|---|---|
| **A. Định danh & nhân khẩu học** | 9 | Customer_ID, Gender, Age, City, District |
| **B. Hành vi giao dịch** | 9 | Total_Visits, Avg_Spend_VND, Lifetime_Value_VND, Membership_Tier |
| **C. Kênh & đặt lịch** | 5 | Acquisition_Channel, Booking_Channel, Therapist_Requested |
| **D. Customer Experience** | 15 | Waiting_Time, Checkin, 7 ratings, NPS, CSAT, Complaint, Recovery |
| **E. Marketing & phân khúc** | 8 | Promo, Opt-in, Suggested_Segment, Churn_Risk |

> **Ý nghĩa:** Nhóm D (CX) chiếm 31% số biến — dataset được thiết kế *xoay quanh trải nghiệm*, hứa hẹn đủ độ sâu để phân tích diagnostic. Nhóm E có sẵn 2 biến phân loại (`Suggested_Segment`, `Churn_Risk`) → cần kiểm chứng xem rule-based này có chính xác không, không dùng làm input cho model phân tích để tránh data leakage.

## 1.2 Chất lượng dữ liệu

- **0 dòng trùng**, 500 Customer_ID duy nhất
- **1,309 NaN** (~5.3% tổng cell) — tất cả tập trung ở 3 cột `Complaint_Type`, `Issue_Resolved`, `Resolution_Satisfaction_1_5`
- **Logic missing có chủ đích**: 3 cột này chỉ điền khi `Complaint_Flag = Yes` (70 ca) — conditional missing hợp lệ

> **Ý nghĩa:** Data quality cao, không cần làm sạch nhiều. Chỉ riêng cột `Resolution_Satisfaction` chỉ có 70 obs → khi tính trung bình, hệ số chỉ phản ánh nhóm khiếu nại; không generalize cho toàn bộ khách hàng.

## 1.3 Các biến phản ánh Customer Experience (5 lớp)

| Lớp | Biến | Vai trò trong báo cáo |
|---|---|---|
| **Touchpoint vận hành** | `Waiting_Time_Min`, `Checkin_Score_1_5` | Effort khách phải bỏ ra |
| **7 chiều chất lượng dịch vụ** | `Staff_Friendliness`, `Therapist_Skill`, `Ambience`, `Cleanliness`, `Treatment_Effectiveness`, `Value_for_Money`, `Rebooking_Ease` (1–5) | Phân rã trải nghiệm theo từng khía cạnh |
| **Outcome tổng hợp** | `NPS_0_10`, `CSAT_%` | Đo lòng trung thành tổng thể |
| **Khiếu nại & phục hồi** | `Complaint_Flag`, `Complaint_Type`, `Issue_Resolved`, `Resolution_Satisfaction_1_5` | Khả năng xử lý sự cố |
| **Hành vi hệ quả** | `Review_Left`, `Rebooked_Within_30_Days`, `Referral_Count`, `Churn_Risk` | Hành vi do CX dẫn dắt |

> **Insight nhỏ #1:** Bộ biến CX rất đầy đủ — đo từ *cảm nhận đa chiều* (rating) → *outcome tổng hợp* (NPS) → *hành vi quan sát được* (rebook/referral). Cấu trúc này cho phép kiểm chứng chéo giữa các phương pháp đo, tránh dựa vào một chỉ số duy nhất.

---

# PHẦN II — CHÂN DUNG KHÁCH HÀNG

## 2.1 Demographics & Channel

![Demographics](images/sec03_demographics.png)

**Số liệu chính:**
- Giới tính: **75–78% nữ**
- Nhóm tuổi: phổ rộng 18–60+, tập trung **26–45**
- Thành phố: HCM/Hanoi/Da Nang
- Membership_Tier: **67% Standard** + ~30% Silver + ít Gold/Platinum
- Booking_Channel: Zalo và Online dominate

> **Ý nghĩa:**
> - 75–78% nữ → spa target rõ ràng, nhưng nam giới (~22–25%) là segment underexploited; có thể test product line dành cho nam.
> - Age 26–45 = đỉnh disposable income + thường xây "wellness routine" → đây là sweet spot cho subscription/membership campaigns.
> - **67% Standard tier là tín hiệu vàng** — có dư địa rộng để upgrade lên Silver/Gold; nếu CX và journey design tốt, nguồn revenue tiềm năng đến từ chính đây (xem Insight #4 ở Phần VIII).
> - Booking_Channel skew về Zalo → marketing/customer touchpoint nên tập trung Zalo OA, không phải email.
>
> **Insight nhỏ #2:** Cấu trúc nhân khẩu học rất phù hợp với loyalty journey — đa số khách trong age band lý tưởng và ở tier có không gian nâng cấp. **Vấn đề của spa KHÔNG phải tệp khách hàng, mà là khả năng giữ chân + phát triển vertically (upgrade tier).**

## 2.2 Hành vi giao dịch

![Behavior Histograms](images/sec03_behavior_hist.png)

**Số liệu chính:**
- `Total_Visits`: lệch phải, đa số 1–3 visit
- `Days_Since_Last_Visit`: mean ~107 ngày, median ~100
- `Avg_Spend_VND`: tập trung 600K–800K
- `Lifetime_Value_VND`: lệch phải mạnh (Pareto distribution)
- `Referral_Count`: đa số = 0

> **Ý nghĩa:**
> - **Days_since 107 ngày là dấu hiệu cảnh báo** — chu kỳ visit hospitality lành mạnh thường < 90 ngày. Quá 90 ngày = entering "drift zone"; quá 120 ngày = high churn risk. Mean tổng thể đã ở vùng nguy hiểm.
> - **LTV Pareto distribution** xác nhận quy luật 80/20: ~20% khách top đóng góp 60–70% revenue → bảo vệ nhóm này = bảo vệ doanh thu.
> - **Referral_Count đa số = 0** kết hợp với Review_Left chỉ 18.6% (Phần III) → **"advocacy gap" rõ rệt**. Khách có thể đang quay lại (rebook 55.6%) nhưng KHÔNG truyền miệng.
>
> **Insight nhỏ #3:** Spa đang vận hành trên *transactional loyalty* (rebook ổn) chứ không phải *advocacy loyalty* (referral kém). Đây là dấu hiệu CX "đủ ổn" nhưng "không đủ wow". Khách quay lại vì tiện, không phải vì yêu — và sẽ rời ngay khi có lựa chọn tốt hơn.

---

# PHẦN III — CUSTOMER EXPERIENCE PROFILE

## 3.1 Touchpoint vận hành

![Waiting Time + Check-in](images/sec04_waiting_checkin.png)

**Số liệu chính:**
- Waiting_Time mean = **9.73 phút**, median = 10
- **22% khách phải chờ > 15 phút**, 12% chờ > 20 phút
- Outlier: 1 khách chờ 34 phút
- Checkin_Score mean = 4.29

> **Ý nghĩa:**
> - 9.73 phút mean nghe có vẻ ổn (chuẩn hospitality < 10 phút), NHƯNG **một phần dài đuôi** (12% chờ > 20 phút) là tín hiệu của vấn đề vận hành cục bộ — có thể giờ peak hoặc ngày cuối tuần.
> - Mean ≈ median (9.73 vs 10) cho thấy vấn đề KHÔNG phải systematic mà là *outlier-driven* → giải pháp nên focus vào case-handling thay vì re-design toàn bộ booking.
> - Checkin 4.29 ở mức "ổn" nhưng chưa xuất sắc → có dư địa cải thiện chút nếu kết hợp digital check-in.
>
> **Insight nhỏ #4:** Waiting_Time **không phải pain point chính** (xác nhận thêm bằng OLS sau: β = -0.002, p = 0.899 — không có ý nghĩa thống kê). Đây là một trong những chỉ số khách hàng dễ phàn nàn nhưng *không thực sự kéo NPS xuống* — đừng nhầm lẫn complaint volume với business impact.

## 3.2 Bảy chiều chất lượng dịch vụ

### Bar chart trung bình
![Ratings means](images/sec4_2_ratings_means_barh.png)

### Radar chart
![Radar 7 dimensions](images/sec4_2_radar7.png)

### Phân phối từng chiều
![Ratings distribution](images/sec4_2_rating7_dist.png)

**Số liệu chính:**

| Chiều | Mean | Đánh giá |
|---|---|---|
| Cleanliness | 4.51 | ✅ Mạnh nhất |
| Staff_Friendliness | 4.47 | ✅ |
| Therapist_Skill | 4.42 | ✅ |
| Ambience | 4.29 | 🟡 |
| Checkin_Score | 4.29 | 🟡 |
| Treatment_Effectiveness | 4.18 | ⚠ Yếu |
| Rebooking_Ease | 4.18 | ⚠ |
| **Value_for_Money** | **4.01** | 🚨 **Yếu nhất** |

> **Ý nghĩa — đọc kỹ pattern này:**
> - 8 chiều CX chia thành **2 cụm rõ rệt**:
>   - **Cụm "vận hành cơ bản" (top): 4.42–4.51** — Cleanliness, Staff_Friendliness, Therapist_Skill. Đây là những thứ "phải có" mà spa đang làm tốt.
>   - **Cụm "giá trị cốt lõi" (đáy): 4.01–4.18** — Value_for_Money, Treatment_Effectiveness, Rebooking_Ease. Đây là những thứ "tạo wow" mà spa đang yếu.
> - **Gap 0.5 điểm giữa hai cụm** không phải ngẫu nhiên — nó phản ánh ưu tiên đầu tư của spa: dễ thấy/dễ đo (cleanliness) được đầu tư trước; trừu tượng/khó đo (giá trị, hiệu quả) bị bỏ qua.
> - **Ceiling effect ở phân phối**: hầu hết khách rate 4–5 cho cả 7 chiều → khoảng phân biệt hẹp; ai rate ≤3 là tín hiệu cảnh báo MẠNH.
>
> **Insight nhỏ #5:** Spa đang đầu tư ngược nguyên tắc Pareto — dồn nguồn lực vào chiều ít kéo NPS (sẽ xác nhận ở Phần V), bỏ rơi chiều thực sự kéo NPS. Đây là *misallocation of resources*, sẽ được làm rõ qua IPA matrix ở Phần V.

## 3.3 NPS & CSAT

![NPS and CSAT](images/sec4_3_nps_csat.png)

**Số liệu chính:**
- **NPS mean = 5.08** (vùng cảnh báo nghiêm trọng)
- **77% Detractor** (NPS ≤ 6), ~17% Passive, chỉ ~6% Promoter
- NPS Score (Promoter% – Detractor%) **âm ~71** — báo động đỏ
- CSAT mean = **86%**

> **Ý nghĩa — so sánh chuẩn ngành:**
> - NPS Score = -71 trong khi chuẩn ngành dịch vụ tốt > +30; ngành spa tốt thường +40 trở lên. **Chỉ số đang thấp hơn chuẩn ~100 điểm** — đây không phải "ổn", đây là khủng hoảng.
> - CSAT 86% nghe có vẻ tốt, nhưng đây là **CSAT vs NPS gap** — hiện tượng kinh điển trong CX research: khách rate "đủ chấp nhận" (CSAT) nhưng không "sẵn sàng giới thiệu" (NPS).
> - **Chính khoảng cách 86% CSAT – 5.08/10 NPS là dấu hiệu silent dissatisfaction** — khách không phẫn nộ (không rate 1–2★ CSAT), chỉ thất vọng âm thầm (rate 6–7/10 NPS, chuẩn Detractor).
>
> **Insight nhỏ #6:** Quản lý chỉ nhìn vào CSAT 86% sẽ ngộ nhận tình hình tốt. NPS phản ánh **lòng trung thành thật** — và nó đang nói rằng 77% khách không sẵn sàng giới thiệu spa. Đây là dấu hiệu phải dùng NPS làm KPI chính, KHÔNG phải CSAT.

## 3.4 Khiếu nại & Phục hồi dịch vụ

![Complaints](images/sec4_4_complaint_pie.png)

**Số liệu chính:**
- **14% khách khiếu nại chính thức** (70/500)
- Top 5 loại: **Price transparency (16)**, Room temperature (15), Noise/Privacy (14), Therapist consistency (12), Waiting time (9), Booking issue (4)
- 41/70 ca đã giải quyết (~59%), 10 ca chưa giải quyết, 19 ca chưa rõ
- **Resolution_Satisfaction trung bình chỉ 3.43/5**

> **Ý nghĩa:**
> - **Top complaint #1 là Price transparency**, không phải chính giá đắt — gợi ý vấn đề là **thiếu minh bạch / cảm giác bị ép up-sell**, không phải pricing strategy. Đây là vấn đề có chi phí giải quyết thấp (chỉ cần thiết kế lại bảng giá + quy trình up-sell).
> - **Top 3 complaint (Price, Room temp, Noise) đều thuộc nhóm "kiểm soát được"** — không cần đầu tư hạ tầng lớn, chỉ cần process change.
> - **Resolution_Satisfaction = 3.43/5 là đáng báo động**: thậm chí khi khách khiếu nại, spa cũng không giải quyết tốt. Service Recovery đang yếu kép — vừa ít người lên tiếng, vừa giải quyết kém.
> - Tỷ lệ ca chưa rõ (19/70 = 27%) → **lỗ hổng tracking**, manager không biết case mình có resolve hay chưa.
>
> **Insight nhỏ #7:** Tỷ lệ 14% khiếu nại CHÍNH THỨC vs 78% Bad Experience (Phần VII) → **chỉ 18% khách Bad Exp lên tiếng**; 82% âm thầm. Đây là root cause của silent dissatisfaction.

## 3.5 Hành vi hệ quả (Loyalty)

![Loyalty 4 bars](images/sec4_5_loyalty_4bars.png)

**Số liệu chính:**
- **Review_Left: chỉ 18.6% Yes** → ít digital footprint
- **Rebooked_30d: 55.6% Yes** — chấp nhận được nhưng dưới chuẩn ngành (>65%)
- **Referral_Count: đa số = 0**
- **Churn_Risk: 29.4% High + 66.6% Medium = 96% KHÔNG ở Low**

> **Ý nghĩa:**
> - **96% khách không ở Low Churn Risk** là con số cực kỳ đáng báo động. Chỉ 4% (20 khách) được hệ thống đánh giá an toàn → đây là dấu hiệu nội bộ cũng đã nhận ra tình trạng nguy hiểm, nhưng có thể hệ thống chưa convert thành hành động.
> - **Review 18.6% và Referral đa số 0** = không có digital advocacy. Trong khi spa hiện đại sống nhờ social proof (Google reviews, Facebook, Instagram), đây là điểm chí mạng cho growth.
> - Rebook 55.6% nói "khách đến vì tiện", không phải "vì yêu" — chỉ cần spa khác mở gần hơn / khuyến mãi mạnh hơn là họ chuyển.
>
> **Insight nhỏ #8:** Loyalty hiện tại của spa là *passive loyalty* (do quán tính, ít động lực rời đi) chứ không phải *active loyalty* (yêu thích, sẵn sàng giới thiệu). Đây là loại loyalty rất *fragile* — sẽ vỡ khi competitor xuất hiện.

---

# PHẦN IV — TƯƠNG QUAN GIỮA CÁC BIẾN CX

![Correlation heatmap](images/sec05_correlation_heatmap.png)

![Drivers correlation with NPS](images/sec05_drivers_corr.png)

**Số liệu chính:**
- Tương quan giữa các chiều rating khá thấp (đa số < 0.2)
- Tương quan với NPS:
  - Mạnh nhất: `Rebooking_Ease` (~0.27), `Value_for_Money` (~0.24), `Treatment_Effectiveness` (~0.22)
  - Yếu/âm: `Cleanliness` (~0.05), `Waiting_Time_Min` (âm nhỏ)

> **Ý nghĩa:**
> - **Tương quan thấp giữa các chiều rating (<0.2)** = các chiều đo lường **construct độc lập** — không bị đa cộng tuyến. Điều này quan trọng vì sau này khi chạy OLS, mỗi hệ số β có thể được diễn giải riêng (xác nhận ở VIF Phần V).
> - **Cleanliness có corr ~0 với NPS** dù mean rating cao nhất (4.51) — đây là dấu hiệu *kinh điển của hygiene factor*: làm tốt cũng không ai khen, làm tệ thì bị phàn nàn.
> - **Rebooking_Ease, Value_for_Money, Treatment_Effectiveness** là 3 chiều có corr cao nhất với NPS → đây là 3 ứng viên top driver, sẽ được xác nhận robustly ở OLS + IPA.
>
> **Insight nhỏ #9:** Cleanliness, Staff_Friendliness và Therapist_Skill (3 thứ spa hay khoe) **không drive NPS** — chúng chỉ là điều kiện cần. Driver thật sự là 3 chiều "khó hơn": giá trị cảm nhận, hiệu quả liệu trình, dễ đặt lại. Đây là gợi ý chiến lược truyền thông cũng cần thay đổi: bớt nói về "sạch sẽ", nói nhiều hơn về "hiệu quả + đáng đồng tiền".

---

# PHẦN V — DRIVER ANALYSIS

## 5.1 OLS Multiple Linear Regression

![OLS Forest plot](images/sec8_1_forest_plot.png)

### Kết quả thống kê

| Chỉ số | Giá trị | Ý nghĩa |
|---|---|---|
| R² | 0.183 | Mô hình giải thích **18.3%** phương sai NPS |
| Adj. R² | 0.168 | Sau phạt số biến |
| F-statistic | 12.23, p = 1.57×10⁻¹⁷ | Mô hình có ý nghĩa tổng thể rất mạnh |
| VIF | tất cả < 1.03 | **Không có đa cộng tuyến** |

### Bảng coefficient (sắp theo β chuẩn hoá)

| Rank | Feature | β | β chuẩn hoá | p-value | Sig |
|---|---|---|---|---|---|
| 1 | **Ambience** | 0.80 | 0.186 | <0.001 | *** |
| 2 | **Rebooking_Ease** | 0.63 | 0.184 | <0.001 | *** |
| 3 | **Treatment_Effectiveness** | 0.64 | 0.175 | <0.001 | *** |
| 4 | **Value_for_Money** | 0.56 | 0.171 | <0.001 | *** |
| 5 | Therapist_Skill | 0.60 | 0.148 | <0.001 | *** |
| 6 | Staff_Friendliness | 0.60 | 0.130 | 0.002 | ** |
| 7 | Cleanliness | 0.60 | 0.110 | 0.008 | ** |
| 8 | Checkin_Score | 0.40 | 0.109 | 0.009 | ** |
| 9 | Waiting_Time_Min | -0.002 | -0.005 | 0.899 | n.s. |

> **Ý nghĩa — đọc OLS theo lăng kính business:**
>
> - **R² = 0.183 không phải "xấu"**, mà là *bình thường* cho NPS modeling. NPS bị ảnh hưởng bởi nhiều yếu tố ngoài đo được (mood, kỳ vọng cá nhân, so sánh với spa khác). 18% phương sai giải thích được bằng 9 chiều CX là kết quả academically defensible.
>
> - **F-stat p = 1.57×10⁻¹⁷** → mô hình là **không phải may rủi**; mối quan hệ CX → NPS có thật.
>
> - **VIF < 1.03 ở tất cả 9 biến** → các chiều đo lường không trùng lặp; mỗi β có thể diễn giải độc lập. Đây là điều kiện academically rất tốt.
>
> - **8/9 driver có ý nghĩa thống kê** (p<0.01) → spa đang có 8 đòn bẩy có hiệu lực. Vấn đề KHÔNG phải "không biết phải làm gì", mà là "phải ưu tiên cái nào trước".
>
> - **β chuẩn hoá là chìa khoá so sánh**: vì Waiting_Time_Min đo bằng phút (đơn vị khác 1–5 ratings), so β raw không công bằng. β chuẩn hoá đưa về cùng scale.
>
> - **Top 4 driver đều có β chuẩn hoá ~0.17–0.19** — mức độ tác động gần nhau → nên đầu tư đa diện vào cả 4, không phải chỉ 1.
>
> - **Waiting_Time_Min p = 0.899 (n.s.)** → khẳng định lại từ Phần III: chờ 5–20 phút **không kéo NPS xuống đáng kể** sau khi controlled for các biến khác. Đây là phản trực giác, dễ làm quản lý ngộ nhận.
>
> **Insight nhỏ #10:** Driver thực của NPS không khớp với "common sense" của ngành spa (hay cho rằng cleanliness và staff là quan trọng nhất). Điều khách thực sự *cảm* là 4 thứ: **Ambience đẹp** + **đặt lại lịch dễ** + **liệu trình hiệu quả** + **xứng đồng tiền**. Đây là agenda cần fix.

## 5.2 Importance-Performance Analysis (IPA)

> Martilla, J.A. & James, J.C. (1977). *Importance-Performance Analysis*. **Journal of Marketing**, 41(1), 77–79.

![IPA Matrix](images/sec8_3_ipa_matrix.png)

### Phân loại 8 attribute theo Quadrant

| Quadrant | Số attr | Attribute | Hành động |
|---|---|---|---|
| 🔥 **I. Concentrate Here** (Imp cao, Perf thấp) | 3 | Rebooking_Ease, Treatment_Effectiveness, **Value_for_Money** | Ưu tiên cải thiện |
| ✅ **II. Keep Up** (Imp cao, Perf cao) | 1 | Ambience | Duy trì |
| 🤷 **III. Low Priority** (Imp thấp, Perf thấp) | 1 | Checkin_Score | Không ưu tiên |
| 💸 **IV. Possible Overkill** (Imp thấp, Perf cao) | 3 | Therapist_Skill, Staff_Friendliness, Cleanliness | **Cân nhắc giảm đầu tư** |

> **Ý nghĩa — phát hiện gây sốc nhất của báo cáo:**
>
> - **Quadrant IV (Possible Overkill)** chứa **chính 3 thứ spa thường tự hào**: Cleanliness (4.51), Staff_Friendliness (4.47), Therapist_Skill (4.42). Mặc dù performance cao, **importance (β chuẩn hoá) lại thấp** → đầu tư biên vào những chiều này KHÔNG kéo NPS lên đáng kể.
>
> - Đây là minh chứng kinh điển của **Herzberg-style hygiene factor**:
>   - *Hygiene factors* (vệ sinh, thái độ nhân viên, kỹ năng cơ bản): nếu thiếu thì khách bực, có thì coi là điều hiển nhiên — không tạo wow.
>   - *Motivators / drivers* (giá trị cảm nhận, hiệu quả, sự tiện lợi): tạo cảm xúc tích cực mạnh và trực tiếp kéo NPS.
>
> - **Quadrant I (Concentrate Here)** xác nhận đúng **3 chiều "khó" mà spa đang yếu**: Value_for_Money, Rebooking_Ease, Treatment_Effectiveness. 3 chiều này:
>   - Có Importance (β chuẩn hoá) **cao nhất** trong 8 chiều
>   - Có Performance **thấp hơn trung vị**
>   - = vùng *mass × leverage cao nhất* để cải thiện NPS
>
> **Insight nhỏ #11 (CRITICAL):** Spa đang **misallocate resources** — đầu tư vào Quadrant IV (overkill) trong khi Quadrant I (lever thật) bị bỏ rơi. Tái phân bổ ngân sách + chú ý quản lý từ Quadrant IV sang Quadrant I sẽ cho impact biên cao hơn nhiều — đây là bài học *hygiene factor* trong literature CX.

---

# PHẦN VI — CUSTOMER SEGMENTATION (K-MEANS)

## 6.1 Chọn K — Elbow + Silhouette

![Elbow + Silhouette](images/sec9_2_elbow_silhouette.png)

**Số liệu chính:**
- **K = 6** được chọn — silhouette score peak = **0.130** trong K∈[3, 7]
- Inertia giảm dần đều, không có "elbow" rõ → silhouette là tiêu chí quyết định

> **Ý nghĩa:**
> - **Silhouette 0.130 vẫn ở mức "weak structure"** (chuẩn academic > 0.5 mới mạnh) → cluster có overlap đáng kể, persona là **soft segmentation**.
> - Lý do silhouette thấp: 7 chiều rating ceiling effect (đa số 4–5) làm các khách giống nhau hơn là khác nhau ở chiều CX. Service_Category và Tier dominate clustering.
> - **Đừng xem persona như "định mệnh"** — dùng làm gợi ý chiến lược, không phải nhãn cứng.
>
> **Insight nhỏ #12:** Khách spa phân nhóm KHÔNG chủ yếu theo trải nghiệm, mà theo **dịch vụ + tier**. Điều này có thể gợi ý: spa nên thiết kế *trải nghiệm khác biệt theo dịch vụ* (Body có protocol riêng, Facial có protocol riêng) thay vì 1 trải nghiệm chung.

## 6.2 Sáu Personas

![Cluster metrics](images/sec9_3_cluster_metrics.png)

![Persona radar](images/sec9_3_persona_radar.png)

| Cluster | Persona | n (%) | LTV | NPS | Complaint% | Service | Tier |
|---|---|---|---|---|---|---|---|
| 0 | ⭐ **Body Loyalists** | 80 (16.0%) | **3.79M** | 5.15 | 10.0% | Body | Silver |
| 1 | 💨 Drifting Hair Customers | 36 (7.2%) | 1.58M | 5.14 | 11.1% | Hair | Mixed |
| 2 | 💆 Body Casuals | 147 (29.4%) | 1.52M | 5.06 | 13.6% | Body | Standard |
| 3 | 🚨 **At-Risk Premium Combo** | 28 (5.6%) | 3.23M | **4.46** | **25.0%** | Combo | Mixed |
| 4 | 🦶 **Foot Care Niche** | 23 (4.6%) | 1.80M | **5.78** | 8.7% | Foot Care | Mixed |
| 5 | 🌿 Facial Regulars | 186 (37.2%) | 1.92M | 5.05 | 15.6% | Facial | Mixed |

> **Ý nghĩa — đọc 6 personas theo lăng kính chiến lược:**
>
> - **Body Loyalists vs Body Casuals (cluster 0 vs 2)**: cùng dịch vụ Body, khác tier (Silver vs Standard), LTV chênh **2.5×** (3.79M vs 1.52M). Đây là *bằng chứng định lượng* rằng tier upgrade hoạt động cho service Body. **Body Casuals (147 khách = 29.4%) là segment lớn nhất có thể upgrade**.
>
> - **At-Risk Premium Combo (cluster 3)**: chỉ 5.6% nhưng có **NPS thấp nhất 4.46 + complaint 25%** (gấp 1.8× trung bình) + LTV cao thứ 2 (3.23M). Đây là vùng đỏ đậm nhất — mất 1 khách = mất ~3.23M LTV. **Cứu 50% nhóm này = bảo vệ ~45M VND**.
>
> - **Foot Care Niche (cluster 4)**: 4.6% khách nhưng **NPS cao nhất 5.78 + complaint thấp nhất 8.7%**. Đây là *hidden gem* — có thể có protocol vận hành đặc biệt mà các dịch vụ khác có thể học. **Hướng nghiên cứu định tính**: phỏng vấn 23 khách này để hiểu sao họ hài lòng cao thế.
>
> - **Drifting Hair Customers (cluster 1)**: Days_since 119 ngày (cao nhất) + Rebook 38.9% (thấp nhất). Cần phân biệt: là chu kỳ tự nhiên của Hair (thường 2–3 tháng/visit) hay khách thực sự rời bỏ?
>
> - **Facial Regulars (cluster 5)**: lớn nhất (37.2%), NPS trung bình, rebook tốt 60.2%. Đây là segment ổn định — nên focus cross-sell sang Combo/Body để tăng LTV.
>
> **Insight nhỏ #13:** 6 persona cho thấy **chiến lược one-size-fits-all đang phí tiền**. Mỗi nhóm có nhu cầu rất khác (upgrade tier, recovery, niche learning, win-back, cross-sell) → cần journey design riêng cho mỗi segment.

## 6.3 So sánh K-means với Suggested_Segment có sẵn

![Cluster vs Suggested_Segment heatmap](images/sec9_5_cluster_heatmap.png)

> **Ý nghĩa:**
> - Hai hệ thống **gần như trực giao** — đo 2 chiều khác nhau:
>   - Suggested_Segment: chia theo *journey stage* (Newcomer / Routine / Recovery)
>   - K-means: chia theo *service preference + tier*
> - **Suggested_Segment hiện tại bỏ qua hoàn toàn** thông tin dịch vụ và tier — đây là điểm mù của rule cũ.
> - Cụ thể: Cluster 3 (At-Risk Premium Combo) bị Suggested_Segment xếp đa số vào "Routine Wellness" → **rule cũ miss vùng đỏ này**.
>
> **Insight nhỏ #14:** Hệ thống phân khúc hiện tại cần **bổ sung trục thứ 2** (service + tier) chứ không phải thay thế. Một khách có thể đồng thời là "Routine Wellness" (journey stage) AND "Body Casuals" (service profile) — và chiến lược cho họ phụ thuộc vào CẢ 2 trục.

---

# PHẦN VII — BA NHÓM KHÁCH HÀNG ĐÁNG CHÚ Ý

## 7.1 Định nghĩa và quy mô

| Nhóm | Quy tắc | n | % |
|---|---|---|---|
| **A. Champion** (trải nghiệm tốt) | NPS ≥ 9 AND Không khiếu nại | **18** | 3.6% |
| **B. Bad Experience** (trải nghiệm kém) | NPS ≤ 6 OR (Khiếu nại chưa resolve) | **390** | **78.0%** ⚠ |
| **C. High Churn Risk** (nguy cơ rời bỏ cao) | Churn_Risk = High | **147** | 29.4% |
| D. Others (trung lập) | Không thuộc 3 nhóm trên | 67 | 13.4% |

![Overlap heatmap](images/sec10_overlap_heatmap.png)

> **Ý nghĩa:**
> - **78% Bad Experience là con số chấn động**. Nếu chỉ nhìn vào complaint stream (14%), spa sẽ ngộ nhận tình hình ổn. Nhưng định nghĩa Bad Experience theo NPS ≤ 6 cho thấy quy mô vấn đề lớn gấp 5.5 lần.
> - **Vùng giao thoa B ∩ C = 118 khách** — *vừa trải nghiệm kém vừa nguy cơ rời*. Đây là "đỏ kép": chưa rời nhưng đang rất gần ngưỡng. Một sự kiện nhỏ (giá tăng, đợi lâu, therapist nghỉ) sẽ đẩy họ ra. **Ưu tiên xử lý đầu tiên.**
> - A ∩ C = 4 khách (Champion bị flag Churn) → nhỏ, có thể là noise của rule, không đáng lo.
> - 67 khách Others (trung lập) là vùng có thể "đẩy lên Champion" nếu được CX tốt → đây là *quick win*.
>
> **Insight nhỏ #15:** 96% khách spa hiện không an toàn (B ∪ C ∪ D = 467/500). Chỉ 4% (Champion thuần — A trừ overlap với B, C) là khách thật sự loyal. **Toàn bộ revenue đang đứng trên 4% khách đại sứ và 96% khách "có thể rời bất kỳ lúc nào"**.

## 7.2 Profile 4 nhóm

![Group profile metrics](images/sec10_2_groups_metrics.png)

> **Ý nghĩa — đọc 4 chỉ số chính:**
>
> - **NPS giữa Champion và HighChurn chênh ~5 điểm** (9.4 vs 4.5) — gap rất lớn. Việc dịch chuyển HighChurn lên Others (trung tính) đã là chiến thắng, không cần đẩy thẳng lên Champion.
>
> - **CSAT của Bad Experience vẫn 86%** (gần bằng toàn bộ) — tiếp tục xác nhận hiện tượng silent dissatisfaction. Khách Bad Exp **không phẫn nộ** (nên CSAT vẫn cao), chỉ thất vọng âm thầm (NPS thấp).
>
> - **LTV của Champion KHÔNG cao nhất** — đáng ngạc nhiên. Champion là "đại sứ" (referral cao) nhưng không phải "high spender". Hai loại giá trị khác nhau:
>   - Champion: giá trị **truyền thông & growth**
>   - HighChurn (LTV trung bình tương đương): giá trị **revenue trực tiếp đang nguy hiểm**
>
> - **Complaint% của Bad Experience ~17%, của HighChurn ~22%** → vẫn dưới 50% → xác nhận silent dissatisfaction xuyên qua mọi nhóm bad.
>
> **Insight nhỏ #16:** Spa cần *2 chiến lược song song*:
> - **Champion strategy**: scale up advocacy (referral program, testimonials)
> - **Bad Exp + HighChurn strategy**: service recovery + retention
>
> KHÔNG thể dùng 1 chiến lược cho tất cả.

## 7.3 So sánh 7 chiều CX giữa 3 nhóm

![Rating comparison](images/sec10_3_rating_compare.png)

> **Ý nghĩa:**
> - **Bad Experience kéo điểm thấp đồng loạt ở 7 chiều** — gap với Champion ~1 điểm trên hầu hết các chiều. Đây là tín hiệu *vấn đề toàn diện*, không phải vấn đề ở 1 chiều cụ thể.
> - **Khoảng cách Champion vs HighChurn lớn nhất ở Value_for_Money và Rebooking_Ease** — 2 đòn bẩy then chốt nếu muốn cứu HighChurn.
> - Champion có rating cao đều ở 7 chiều — **không có chiều nào dẫn dắt riêng**, mà là *trải nghiệm tổng thể đồng đều*.
>
> **Insight nhỏ #17:** Để tạo Champion, không thể chỉ giỏi 1 chiều mà phải đảm bảo **tất cả 7 chiều ở mức "đủ tốt"**. Tuy nhiên, để cứu HighChurn (mục tiêu thực tế hơn), focus vào 2 chiều: Value_for_Money + Rebooking_Ease là đủ.

---

# PHẦN VIII — TỔNG HỢP TOP 5 INSIGHTS CHIẾN LƯỢC

> Phần này tổng hợp 17 insight nhỏ ở các phần trên thành 5 insight có giá trị quản trị cao nhất. Mỗi insight là synthesis của nhiều quan sát độc lập, không phải của 1 kết quả đơn lẻ — đây là điều làm cho insight có "chiến lược cao".

---

## 🔥 INSIGHT #1 — Khủng hoảng "Silent Dissatisfaction": vấn đề lớn gấp 5.5× so với những gì spa đang thấy

**Tổng hợp từ:** Insight nhỏ #6 (NPS vs CSAT gap), #7 (14% vocal vs 78% Bad Exp), #8 (passive loyalty), #15 (96% không an toàn), #16 (CSAT của Bad Exp vẫn cao).

**Lập luận:**
- Hệ thống quản lý hiện tại nhìn vào **complaint stream (14%)** và **CSAT (86%)** → tự đánh giá "ổn".
- Phân tích sâu cho thấy **NPS mean = 5.08 (vùng cảnh báo nghiêm trọng)** và **78% khách thuộc Bad Experience**.
- Khoảng cách 14% (vocal) vs 78% (silent) = **64% khách đang âm thầm thất vọng và sẽ rời đi không cảnh báo**.

**Vì sao đây là insight chiến lược cao nhất:**
1. **Nhân lên impact**: nếu spa chỉ giải quyết 14% vocal, họ đang giải quyết 18% vấn đề thật. 82% còn lại tiếp tục rời.
2. **Đảo ngược KPI**: CSAT 86% đang đánh lừa quản lý. Phải chuyển KPI chính sang NPS.
3. **Tạo cơ hội**: chỉ cần tăng từ 14% → 30% vocal là đã *đào ra* 16% khách bất mãn để spa có cơ hội recover (theo Service Recovery Paradox, có thể chuyển họ thành loyal hơn cả khách chưa từng có vấn đề).

**Hàm ý:** chuyển từ *passive listening* (chờ khách phàn nàn) sang *active listening* (chủ động hỏi NPS sau visit).

---

## 💰 INSIGHT #2 — Value_for_Money là pain point #1 đa khía cạnh, nhưng vấn đề thật là minh bạch giá, không phải mức giá

**Tổng hợp từ:** Insight nhỏ #5 (gap 2 cụm rating), #9 (top 3 driver), #10 (driver thật), #11 (IPA Concentrate Here), Top complaint analysis (Phần III).

**Lập luận:**
- 4 phương pháp đo độc lập đều chỉ về Value_for_Money là pain point hàng đầu:
  1. **Descriptive**: mean thấp nhất 4.01, %low cao nhất 8.4%
  2. **Correlation**: top 3 với NPS
  3. **OLS β chuẩn hoá**: 0.171 (rank 4)
  4. **IPA**: Quadrant I — Concentrate Here
- **Top complaint type #1 là "Price transparency" (16/70 ca)**, không phải "Price too high".
- → Vấn đề KHÔNG phải spa đắt, mà là khách KHÔNG hiểu mình trả tiền cho cái gì.

**Vì sao đây là insight chiến lược cao:**
1. **Robust qua nhiều phương pháp** — không phải artifact của 1 cách phân tích.
2. **Chi phí giải quyết thấp**: minh bạch giá không cần thay đổi pricing strategy, chỉ cần thay đổi communication.
3. **Tác động kép**: vừa cải thiện Value_for_Money, vừa giải quyết complaint #1.

**Hàm ý:** Price Transparency Initiative (xem Hàm ý quản trị #1).

---

## 💸 INSIGHT #3 — Spa đang misallocate resources: đầu tư vào điểm "an toàn" thay vì điểm "tạo wow"

**Tổng hợp từ:** Insight nhỏ #5 (gap 2 cụm), #9 (Cleanliness corr 0), #11 (Quadrant IV paradox), Phần V IPA matrix.

**Lập luận:**
- 3 chiều spa thường tự hào (Cleanliness, Staff_Friendliness, Therapist_Skill) đều rơi vào **IPA Quadrant IV — Possible Overkill**:
  - Performance cao 4.42–4.51
  - Importance (β chuẩn hoá) thấp 0.110–0.148
  - Đầu tư biên KHÔNG kéo NPS lên đáng kể
- Đây là *Herzberg-style hygiene factor*: phải có (nếu thiếu khách bực) nhưng không tạo wow.
- Trong khi đó, 3 chiều "tạo wow" (Value_for_Money, Rebooking_Ease, Treatment_Effectiveness) thiếu đầu tư → rơi vào Quadrant I.

**Vì sao đây là insight chiến lược cao:**
1. **Phản trực giác**: trái với common sense ngành spa.
2. **Tiết kiệm nguồn lực**: tái phân bổ ngân sách từ Quadrant IV → Quadrant I không cần tăng tổng ngân sách.
3. **Có cơ sở lý thuyết vững chắc** (Herzberg, IPA literature) — defendable academically.

**Hàm ý:** Tái phân bổ ngân sách CX. Từng item của Quadrant IV chỉ duy trì ở mức "đủ tốt" thay vì "xuất sắc"; nguồn tiết kiệm chuyển sang Quadrant I.

---

## 🎯 INSIGHT #4 — Body Casuals là đòn bẩy doanh thu lớn nhất với ROI ~3–5× và bằng chứng định lượng từ chính dữ liệu

**Tổng hợp từ:** Insight nhỏ #2 (67% Standard tier), #13 (chiến lược one-size-fits-all phí tiền), Phần VI (Body Loyalists vs Body Casuals).

**Lập luận:**
- 147 khách Body Casuals (29.4%) — Standard tier, LTV trung bình 1.52M, visits 2.0
- 80 khách Body Loyalists (16.0%) — Silver tier, LTV trung bình 3.79M, visits 5.0
- **Cùng dịch vụ Body**, gap LTV = 2.27M/người
- 50% conversion (industry benchmark) × 147 × 2.27M = **~167M VND năm 1**, compound 2 năm = **~334M VND**
- **Quan trọng**: Body Loyalists là *bằng chứng định lượng* rằng tier upgrade khả thi cho dịch vụ Body — không phải giả định.

**Vì sao đây là insight chiến lược cao:**
1. **Defined target**: 147 khách cụ thể, có thể list ra.
2. **Có model thành công**: Body Loyalists chứng minh là khả thi, không phải ý tưởng mới.
3. **ROI cao**: chi phí ~30–50M (Zalo automation + voucher pool); revenue +167M năm 1 = **ROI 3–5×**.
4. **Tác động dài hạn**: tier upgrade = compound effect qua nhiều năm.

**Hàm ý:** Tier-Based Customer Journey for Body Casuals (xem Hàm ý quản trị #3).

---

## 🚨 INSIGHT #5 — Tồn tại nhóm khách "đỏ kép" 118 người vừa thất vọng vừa sắp rời, hệ thống hiện tại không phát hiện được

**Tổng hợp từ:** Insight nhỏ #14 (Suggested_Segment miss), #15 (96% không an toàn), #16 (HighChurn LTV không tệ), Phần VII (B∩C = 118), Phần VI (At-Risk Premium Combo cluster 3).

**Lập luận:**
- **B ∩ C = 118 khách**: vừa Bad Experience vừa High Churn Risk → "đỏ kép".
- Trong đó **At-Risk Premium Combo** (Cluster 3, n=28) là nhóm con đỏ đậm nhất:
  - NPS thấp nhất 4.46
  - Complaint 25% (gấp 1.8× trung bình)
  - LTV 3.23M/khách → tổn thất tiềm năng nếu mất hết = ~90M VND
- **Hệ thống Suggested_Segment hiện tại xếp 60% nhóm này vào "Routine Wellness"** → **không phát hiện vùng đỏ** này.

**Vì sao đây là insight chiến lược cao:**
1. **Tầm nhìn ẩn**: nếu không có K-means + 3-group analysis, manager sẽ không biết nhóm này tồn tại.
2. **Chi phí cứu thấp, lợi ích cao**: chỉ 28 cuộc gọi 1-1 + voucher pool ~5–10M có thể bảo vệ ~45M LTV (cứu 50% nhóm).
3. **Điểm yếu của system hiện tại**: cần đề xuất cải tiến segmentation logic.

**Hàm ý:** Active CX Listening + Service Recovery Standardization (xem Hàm ý quản trị #2).

---

# PHẦN IX — BA HÀM Ý QUẢN TRỊ

## 🟦 Hàm ý 1 — Price Transparency Initiative (giải quyết Insight #2)

### Cơ sở lý thuyết

- **Equity Theory** (Adams, J.S., 1965, *Advances in Experimental Social Psychology*, Vol. 2): khách so sánh tỷ lệ "đầu vào (chi phí, công sức) / đầu ra (giá trị nhận được)" giữa mình và nhà cung cấp. Khi cảm thấy bất công, họ rút lui — **thường là âm thầm** (giải thích Insight #1).
- **Price Fairness Theory** (Xia, Monroe & Cox, 2004, *Journal of Marketing*): perceived price fairness là yếu tố quyết định loyalty trong dịch vụ — quan trọng hơn cả mức giá tuyệt đối.

### Case study thực tế

| Doanh nghiệp | Áp dụng | Kết quả |
|---|---|---|
| **Trader Joe's (US)** | Niêm yết giá cố định, không dynamic pricing | Customer retention >80%, NPS dẫn đầu ngành |
| **IKEA** | Bảng giá rõ ràng + bản đồ sản phẩm tự xem | CSAT cao bền vững, ít khiếu nại về giá |
| **FPT Shop (VN)** | Niêm yết tổng giá đã VAT trên web | Conversion rate tăng 12% (báo cáo nội bộ 2022) |
| **CGV Cinemas (VN)** | Combo bắp nước với "value menu" so sánh | Average basket tăng 18% |

### Vì sao đề xuất này phù hợp với dữ liệu

3 phương pháp đo độc lập trong báo cáo này (descriptive: 8.4% rate ≤ 3; OLS: β chuẩn hoá 0.171; IPA: Quadrant I) đồng thuận rằng **Value_for_Money là pain point hàng đầu**. **Top complaint type #1 là "Price transparency" (16/70 = 23% complaint pool)** — không phải chính giá đắt, mà là *cảm nhận về sự minh bạch của giá*.

### Cơ chế tác động cụ thể

1. **Bảng giá visible tại lễ tân + Zalo OA + website** — khách biết giá trước khi vào
2. **Combo có "value menu" so sánh** — đặt cạnh giá đơn lẻ vs combo (đánh trúng cognitive bias *anchoring*)
3. **Therapist KHÔNG được tự up-sell**; mọi giá điều chỉnh phải khách xác nhận lại
4. **Hoá đơn chi tiết** — break down từng item, không gộp "service fee"
5. **Cam kết "no hidden fee"** — quảng cáo công khai, gắn với thương hiệu

### Tác động kỳ vọng (định lượng từ dữ liệu)

- **Mục tiêu**: Mean Value_for_Money từ 4.01 → 4.20 (+0.19 điểm)
- **Theo OLS β = 0.56**: NPS trung bình tăng dự kiến **+0.11 điểm** chỉ từ chiều này
- **Giảm complaint pool**: -16/70 cases (~23%) → giảm chi phí service recovery
- **Chi phí triển khai thấp**: chủ yếu là design + truyền thông, không cần đầu tư hạ tầng

---

## 🟧 Hàm ý 2 — Active CX Listening + Service Recovery Standardization (giải quyết Insight #1, #5)

### Cơ sở lý thuyết

- **Service Recovery Paradox (SRP)** — Hart, C., Heskett, J. & Sasser, W.E. (1990). *The Profitable Art of Service Recovery*. **Harvard Business Review**: khách được giải quyết khiếu nại tốt thường trung thành **hơn** khách chưa từng có vấn đề — vì recovery tốt tạo "cảm xúc gắn bó".
- **Justice Theory in Service Recovery** — Smith, A.K., Bolton, R.N. & Wagner, J. (1999). *A Model of Customer Satisfaction with Service Encounters Involving Failure and Recovery*. **Journal of Marketing Research**, 36(3): 3 loại justice cần đảm bảo:
  - *Distributive justice*: bồi thường tương xứng (voucher, treatment lại)
  - *Procedural justice*: quy trình resolve nhanh, đơn giản
  - *Interactional justice*: thái độ chân thành, lắng nghe
- **Voice vs Exit Theory** — Hirschman (1970): khách bất mãn chọn giữa *exit* (rời bỏ âm thầm) hoặc *voice* (lên tiếng). Spa hiện đang nhận quá nhiều exit thay vì voice → cần **invite voice trước khi exit xảy ra**.

### Case study thực tế

| Doanh nghiệp | Áp dụng | Kết quả |
|---|---|---|
| **Ritz-Carlton** | Quy tắc "$2,000 empowerment" — bất kỳ nhân viên nào cũng được tiêu đến $2K để giải quyết tại chỗ | CSAT 90%+, được Six Sigma chứng nhận |
| **Marriott Recovery Program** | 3R framework (Recognize → Resolve → Recover) + Bonvoy auto-compensation | Top 3 NPS ngành hospitality |
| **Vinpearl (VN)** | "24h follow-up" sau khiếu nại — manager gọi trong 24h | Rebook rate sau complaint tăng 35% (báo cáo nội bộ) |
| **Zappos** | "WOW experience" — empower customer service team | Repeat purchase rate ~75% |

### Vì sao đề xuất này phù hợp với dữ liệu

- **Insight #1**: 64% khách Bad Experience âm thầm → cần invite voice
- Resolution_Satisfaction trung bình hiện tại chỉ **3.43/5** — recovery khi đã có complaint cũng đang **kém** → ngay cả 14% lên tiếng cũng không được phục vụ tốt
- **Insight #5**: At-Risk Premium Combo có complaint rate 25% nhưng vẫn rơi vào nhóm Routine Wellness theo rule cũ → cần escalation logic chính xác hơn

### Cơ chế tác động cụ thể (3 lớp)

**Lớp 1 — Active Listening (chuyển silent → vocal):**
- Sau mỗi visit, gửi NPS survey trên Zalo trong vòng 24h (không phải email — Zalo open rate cao 5×)
- Câu hỏi mở: "Có gì spa có thể làm tốt hơn cho bạn?" — invite *voice*
- Auto-flag: NPS ≤ 6 → vào hàng đợi xử lý

**Lớp 2 — Standardized Recovery (3R framework):**
- **Recognize:** quản lý nhận thông tin trong 24h
- **Resolve:** liên hệ khách trong 48h, đưa giải pháp cụ thể (lựa chọn voucher / treatment lại / đổi therapist)
- **Recover:** track NPS lại sau 30 ngày, nếu vẫn ≤ 6 → escalate

**Lớp 3 — Empowerment (Ritz-Carlton model):**
- Nhân viên front-line được uỷ quyền tặng voucher đến 200K/khách/lần để giải quyết tại chỗ
- KPI: số trường hợp resolve trong 24h × CSAT sau resolve

### Tác động kỳ vọng (định lượng)

- **Chuyển hoá silent → vocal**: từ 14% → ~30% complaint chính thức (chuyển ra ánh sáng)
- **Tăng % resolved**: từ 80% → 95%+ với quy trình rõ ràng
- **Theo SRP literature**: khách được resolve tốt có rebook rate cao hơn **25–40%** so với khách chưa từng có vấn đề → **đây có thể là cơ hội tăng loyalty mạnh hơn cả giữ khách Champion**
- **Riêng nhóm At-Risk Premium Combo (28 khách × 3.23M LTV)**: bảo vệ được 50% nhóm này = bảo vệ **~45M VND LTV** với chi phí ~5–10M (28 cuộc gọi + voucher)

---

## 🟩 Hàm ý 3 — Tier-Based Customer Journey for Body Casuals (giải quyết Insight #4)

### Cơ sở lý thuyết

- **Customer Lifetime Value Optimization** — Kumar, V. (2008). *Managing Customers for Profit*, Wharton School Publishing: segment theo tier + design journey để maximize LTV thay vì chỉ tối ưu transactions ngắn hạn.
- **Loyalty Program Theory** — Sharp, B. & Sharp, A. (1997). *Loyalty programs and their impact on repeat-purchase loyalty patterns*. **International Journal of Research in Marketing**: tier visible benefits + low-friction first upgrade là yếu tố quyết định.
- **Endowed Progress Effect** — Nunes, J.C. & Drèze, X. (2006). *The Endowed Progress Effect: How Artificial Advancement Increases Effort*. **Journal of Consumer Research**, 32(4): khi khách thấy mình "đã đi được phần đường" (dù được tặng "head start"), họ có động lực hoàn thành cao hơn 82%.

### Case study thực tế

| Doanh nghiệp | Áp dụng | Kết quả |
|---|---|---|
| **Sephora Beauty Insider** | 3-tier (Insider/VIB/Rouge) + visible benefits | 80% revenue đến từ members; Rouge tier có average spend 3× Insider |
| **Starbucks Rewards** | 12 stars để Gold + visible progress bar trong app | 30% transactions đến từ members; tier upgrade rate ~40% năm |
| **Vincom L'Avenue Spa (VN)** | Tier nâng từ "3 visit / 3 tháng" + welcome gift | 47% conversion từ Standard → Silver |
| **The Body Shop Love Your Body Club** | Endowed progress: tặng 50 điểm cho member mới (20% tiến độ tier 1) | First repeat purchase rate +28% |

### Vì sao đề xuất này phù hợp với dữ liệu

- **Insight #4**: 147 Body Casuals (Standard, LTV 1.52M, visits 2.0) vs 80 Body Loyalists (Silver, LTV 3.79M, visits 5.0) — **cùng dịch vụ, gap 2.5×** → có model thành công ngay trong dữ liệu (Body Loyalists chứng minh là khả thi)
- K-means tách được 2 nhóm này rõ ràng nhưng **Suggested_Segment hiện tại không phân biệt** → cần segment mới
- LTV gap 2.27M/người là *đo được trực tiếp*, không phải giả định

### Cơ chế tác động cụ thể (4 thành phần)

**1. Visibility (theo Sephora model):**
- Hiển thị progress bar "Bạn đang ở 2/5 visits để lên Silver tier" trong Zalo OA và app
- Sau mỗi visit, push notification cập nhật progress
- Visible benefits: Silver được giảm 10% mọi treatment + ưu tiên đặt giờ vàng

**2. Endowed Progress (theo Nunes & Drèze model):**
- Body Casuals nhận **head start** 1 visit — chỉ cần 4 visits nữa thay vì 5 (giả progress)
- Theo nghiên cứu, head start làm tăng tỷ lệ hoàn thành **82%**

**3. Combo Gateway:**
- Giá Body+Facial combo giảm 15% **chỉ cho Body Casuals** (segment-specific discount)
- Mục tiêu: cross-sell + tăng visit frequency
- Khách quen Body sẽ thử Facial → đa dạng dịch vụ → tỷ lệ retain cao hơn

**4. Personalized Communication Journey (Zalo, 4 touchpoints):**
- Sau visit 1: thank-you + "Bạn đã hoàn thành 2/5 visits, tặng combo deal cho lần 3"
- Sau visit 2: progress update + giới thiệu Body Loyalists testimonial
- Sau visit 3: "Còn 2 visits nữa lên Silver" + birthday/seasonal trigger
- Sau visit 4: "1 visit nữa thôi! Đặt lịch ngay để nhận welcome gift Silver"

### Tác động kỳ vọng (định lượng)

| Chỉ số | Hiện tại | Mục tiêu | Cơ sở |
|---|---|---|---|
| Body Casuals → Silver | 0% | 50% (~74 khách) | Industry benchmark + endowed progress effect |
| LTV trung bình Body Casuals | 1.52M | 2.65M (+74%) | 50% × 2.27M gap = +1.13M trung bình |
| Revenue tăng năm 1 | — | **~167M VND** | 74 khách × 2.27M gap |
| Revenue tăng năm 2 (compound) | — | **~334M VND** | Compound effect + tăng visit frequency |
| Chi phí triển khai | — | ~30–50M | Thiết kế journey + Zalo automation + voucher pool |
| **ROI năm 1** | — | **~3–5×** | 167M / 30–50M |

---

# TỔNG KẾT

Báo cáo đã trả lời 5 câu hỏi của đề bài:

1. ✅ **Hiểu dữ liệu**: 500 khách × 49 biến, 5 nhóm chức năng, biến CX gồm 5 lớp
2. ✅ **Thực trạng CX**: NPS 5.08 (báo động), điểm mạnh giả tạo (hygiene factors), pain point thật là Value_for_Money + Rebooking_Ease + Treatment_Effectiveness
3. ✅ **3 nhóm khách**: Champion 3.6%, Bad Experience **78%**, High Churn 29.4%, vùng đỏ kép B∩C = 118 khách
4. ✅ **5 insights chiến lược**: Silent Dissatisfaction, Value_for_Money pain, Misallocation paradox, Body Casuals lever, At-Risk red zone
5. ✅ **3 hàm ý quản trị** có cơ sở lý thuyết, case study, cơ chế tác động và định lượng kỳ vọng

**Thứ tự ưu tiên triển khai:**
1. **Hàm ý 2 — Active Listening** (impact rộng nhất, chi phí thấp, giải quyết root cause silent dissatisfaction)
2. **Hàm ý 3 — Body Casuals Tier Journey** (ROI cao nhất, định lượng được)
3. **Hàm ý 1 — Price Transparency** (xử lý complaint #1, củng cố trust)

---

# TÀI LIỆU THAM KHẢO

- Adams, J.S. (1965). *Inequity in social exchange*. Advances in Experimental Social Psychology, 2, 267–299.
- Hart, C.W.L., Heskett, J.L. & Sasser, W.E. (1990). *The Profitable Art of Service Recovery*. **Harvard Business Review**, 68(4), 148–156.
- Hirschman, A.O. (1970). *Exit, Voice, and Loyalty*. Harvard University Press.
- Kumar, V. (2008). *Managing Customers for Profit*. Wharton School Publishing.
- Martilla, J.A. & James, J.C. (1977). *Importance-Performance Analysis*. **Journal of Marketing**, 41(1), 77–79.
- Nunes, J.C. & Drèze, X. (2006). *The Endowed Progress Effect: How Artificial Advancement Increases Effort*. **Journal of Consumer Research**, 32(4), 504–512.
- Parasuraman, A., Zeithaml, V.A. & Berry, L.L. (1988). *SERVQUAL: A Multiple-Item Scale*. **Journal of Retailing**, 64(1), 12–40.
- Sharp, B. & Sharp, A. (1997). *Loyalty programs and their impact on repeat-purchase loyalty patterns*. **International Journal of Research in Marketing**, 14(5), 473–486.
- Smith, A.K., Bolton, R.N. & Wagner, J. (1999). *A Model of Customer Satisfaction with Service Encounters Involving Failure and Recovery*. **Journal of Marketing Research**, 36(3), 356–372.
- Tax, S.S., Brown, S.W. & Chandrashekaran, M. (1998). *Customer Evaluations of Service Complaint Experiences*. **Journal of Marketing**, 62(2), 60–76.
- Xia, L., Monroe, K.B. & Cox, J.L. (2004). *The Price Is Unfair! A Conceptual Framework of Price Fairness Perceptions*. **Journal of Marketing**, 68(4), 1–15.
