# Bài 1: Phân Tích & Lựa Chọn Chiến Lược Tài Liệu Hóa

## Đáp án: Chọn Phương án B (Antigravity index toàn bộ workspace)

## Lý do chọn Phương án B

- **Giữ trọn ngữ cảnh toàn dự án (full-context):** Antigravity index toàn bộ thư mục `Guai-api`, nên AI "nhìn thấy" đồng thời Controller, Service, Repository và JWT Security Filter. Logic Checkout trải dài qua nhiều file, nên chỉ khi có bức tranh tổng thể AI mới lần được toàn bộ luồng xử lý.
- **Tự động lần theo luồng (flow tracing):** Prompt yêu cầu AI đi từ endpoint `/api/v1/checkout` xuyên qua các service và filter bảo mật. Antigravity theo được các lời gọi hàm giữa các file mà không cần con người chỉ định thủ công từng đoạn.
- **Đầu ra đúng chuẩn SRS:** Prompt đã định rõ vai trò (Act as a System Analyst) và định dạng đầu ra (Pre-conditions, Main flow, Exceptions). Đây là cách phát huy sức mạnh "ngữ cảnh hóa" đã học ở Session 10 — vừa có context, vừa có ràng buộc rõ ràng về format.
- **Bao phủ cả nhánh ngoại lệ và bảo mật:** Vì đọc được cả JWT Security Filter, AI nắm được các điều kiện xác thực/ủy quyền — thứ dễ bị bỏ sót nếu chỉ đọc riêng lẻ từng file nghiệp vụ.

## Lý do loại trừ Phương án A (VSCode + Copilot, bôi đen từng đoạn)

- **Thất thoát ngữ cảnh nghiêm trọng (context loss):** Copilot Chat chỉ thấy đoạn code đang bôi đen, không biết đoạn đó được gọi từ đâu hay dẫn đến đâu. Mỗi lần giải thích là một mảnh rời rạc.
- **Gánh nặng tổng hợp dồn lên con người:** AI chỉ giải thích từng mẩu, còn việc ráp lại thành luồng nghiệp vụ hoàn chỉnh vẫn do người làm thủ công — dễ sai sót, dễ bỏ sót nhánh xử lý.
- **Rủi ro bỏ sót logic bảo mật:** Nếu quên bôi đen JWT Filter, toàn bộ phần xác thực sẽ vắng mặt trong tài liệu.

## Lý do loại trừ Phương án C (Copy-paste vào ChatGPT/Gemini web)

- **Ngữ cảnh không đầy đủ và dễ sai lệch:** Chỉ dán 5 file được chọn thủ công. Nếu luồng thật sự đi qua file thứ 6 không được copy, AI sẽ suy đoán hoặc bịa (hallucination) phần còn thiếu.
- **Mất liên kết cấu trúc dự án:** Khi paste rời rạc, AI không biết cấu trúc package, quan hệ import, hay quy ước đặt tên — tài liệu sinh ra dễ chung chung, không khớp thực tế dự án.
- **Rủi ro thủ công và bảo mật:** Copy-paste tay dễ thiếu file, sai thứ tự; đồng thời dán mã nguồn nội bộ lên công cụ web ngoài là rủi ro về bảo mật dữ liệu.

## Kết luận

Phương án B tối ưu vì kết hợp được **ngữ cảnh toàn dự án + prompt có vai trò và định dạng rõ ràng**, đúng tinh thần "ngữ cảnh hóa" của Antigravity trong Session 10. A và C đều thất bại chủ yếu ở **context loss** — A do đọc rời từng đoạn, C do context bị cắt xén và mất cấu trúc dự án.
