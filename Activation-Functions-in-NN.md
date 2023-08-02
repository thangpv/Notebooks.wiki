# 1. Sigmoid
![image](https://github.com/thangpv/Notebooks/assets/11452336/568a2e56-a983-4a6e-82b2-a08207a05496)
Nhược điểm:
- Bão hòa và triệt tiêu gradient
- Không đối xứng qua 0 -> khó hội tụ
# 2. Tanh
![image](https://github.com/thangpv/Notebooks/assets/11452336/b7d5502d-9dfc-4557-a8a6-e7b57139eacb)
Tanh như sigmoid khi bị triệt tiệu đạo hàm ở 2 đầu nhưng đối xứng qua 0.
# 3. Relu
![image](https://github.com/thangpv/Notebooks/assets/11452336/b478f828-ffc5-4627-945b-b3d03552bcb4)
- Hội tụ nhanh (6x so với Tanh)
- Tính toán nhanh hơn (k dùng exp như sigmoid, tanh)
- Với giá trị <0 -> 0 (dying ReLU) -> ra đời LeakyReLU
- Khi learning rate lớn -> weight có thể đc cập nhật làm tất cả neuron dừng cập nhật
# 4. Leaky ReLU
![image](https://github.com/thangpv/Notebooks/assets/11452336/506c110c-971f-4559-bb22-977033110839)
# 5. Maxout
![image](https://github.com/thangpv/Notebooks/assets/11452336/cdb5531b-6dff-473e-abf3-f12341217721)
