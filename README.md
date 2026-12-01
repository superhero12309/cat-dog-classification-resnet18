# Phân loại chó và mèo bằng ResNet18

Dự án thị giác máy tính sử dụng transfer learning với ResNet18 pretrained trên ImageNet để phân loại ảnh chó và mèo.

## Nội dung

- [Notebook mã nguồn](Source%20code/source_code.ipynb): xử lý dữ liệu, huấn luyện, đánh giá và demo Gradio.
- [Báo cáo tổng kết](B%C3%A1o%20c%C3%A1o%20t%E1%BB%95ng%20k%E1%BA%BFt/report.pdf).
- [Slide trình bày](Slide%20tr%C3%ACnh%20b%C3%A0y/slide.pptx).

## Chạy notebook

1. Chuẩn bị môi trường Python với các thư viện:

   ```bash
   pip install torch torchvision numpy matplotlib pillow scikit-learn gradio jupyter
   ```

2. Chuẩn bị bộ ảnh trong thư mục `petimages`, với hai thư mục con `Cat` và `Dog`. Dữ liệu ảnh và trọng số huấn luyện không có trong repository.
3. Mở `Source code/source_code.ipynb` bằng Jupyter hoặc VS Code. Chỉnh `DATASET_ROOT` trong phần Configuration để trỏ tới thư mục dữ liệu thực tế; đường dẫn tương đối được tính từ thư mục làm việc của kernel.
4. Chạy lần lượt các cell. Lần chạy đầu cần Internet để tải trọng số ResNet18 pretrained. Notebook tự chọn CUDA nếu có GPU tương thích, hoặc CPU.

Dữ liệu được chia thành train 80%, validation 10% và test 10%. Notebook bao gồm biểu đồ huấn luyện, các chỉ số phân loại, confusion matrix, phân tích ảnh dự đoán sai và giao diện Gradio.

Notebook được giữ nguyên cùng các kết quả đầu ra đã lưu. Các thư viện ở trên chưa được cố định phiên bản; có thể cần điều chỉnh môi trường khi chạy lại.
