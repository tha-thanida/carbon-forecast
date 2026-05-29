
**รหัสโครงงาน:**  68-1_33_pkp-s1

**ชื่อโครงงาน (ไทย):** การพยากรณ์การปล่อยก๊าซคาร์บอนไดออกไซด์จากภาคขนส่งของประเทศสหรัฐอเมริกา

**Project Title (Eng):** FORECASTING CARBON DIOXIDE EMISSIONS FROM THE UNITED STATES TRANSPORTATION SECTOR

**อาจารย์ที่ปรึกษาโครงงาน:** อ.ดร. ภัคพร เสาร์ฝั้น

**ผู้จัดทำโครงงาน:** นางสาวฐานิดา ขจรสิทธินพคุณ 6509650344 thanida.khac@dome.tu.ac.th

**รายละเอียดโครงงาน**
โครงงานนี้เป็นโครงงานการวิเคราะห์และพยากรณ์แนวโน้มการปล่อยก๊าซคาร์บอนไดออกไซด์จากภาคการขนส่งของสหรัฐอเมริกา โดยใช้แบบจำลองได้แก่ Linear Regression, Ridge Regression และ Random Forest

---
#
 รายละเอียดการติดตั้งโปรแกรม

## 1. โครงสร้างโฟลเดอร์ย่อย (Directory Tree)

ไฟล์และโฟลเดอร์ต่าง ๆ ภายใน Repository มีโครงสร้างดังต่อไปนี้

```text
2568-2_CS403_Final-Submission-68-1_33_pkp-s1/
│
├── final_reports/ 
│   ├── 68-2_CS403_68-1_33_pkp-s1.pdf
│   ├── 68-2_CS403_68-1_33_pkp-s1_abstract_th.txt
│   └── 68-2_CS403_68-1_33_pkp-s1_abstract_en.txt
│
├── demo/
│   └── 68-2_CS403_68-1_33_pkp-s1_demo.mp4
│
├── Dataset_carbon.xlsx                  # Dataset used in the project
│
├── forecasting_multivariate.ipynb       # Multivariable forecasting model
│
├── forecasting_univariate.ipynb         # Univariable forecasting model
│
└── README.md
```
## 2. โปรแกรมที่ใช้ในโครงงาน

โปรแกรมนี้พัฒนาด้วยภาษา Python ผู้ใช้งานจำเป็นต้องติดตั้งโปรแกรมและไลบรารีที่เกี่ยวข้องก่อนเริ่มต้นใช้งาน

### 2.1 โปรแกรมที่จำเป็นต้องติดตั้ง

- Python เวอร์ชัน 3.13 หรือสูงกว่า
- Jupyter Notebook
- pip สำหรับจัดการ Python packages

### 2.2 Python Libraries ที่จำเป็น

- pandas
- numpy
- seaborn
- matplotlib
- scikit-learn
---

## 3. ขั้นตอนการติดตั้ง

**1. Clone GitHub Repository**

```bash
git clone <https://github.com/ComSciThammasatU/2568-2-cs403-final-submission-68-1_33_pkp-s1.git>
```

**2. เปิดใช้งานโฟลเดอร์**
```bash
cd 2568-2-cs403-final-submission-68-1_33_pkp-s1
```
**3. ติดตั้งโปรแกรมและไลบรารีที่ต้องใช้งาน**

ติดตั้งไลบรารีที่ใช้ในการพัฒนาและรันโปรแกรม

```bash
pip install pandas numpy matplotlib seaborn scikit-learn notebook
```

**4. เปิดใช้งาน Jupyter Notebook**

```bash
jupyter notebook
```

หลังจากรันคำสั่ง ระบบจะเปิด Jupyter Notebook ผ่าน Web Browser โดยอัตโนมัติ

**เปิดไฟล์ Notebook ที่ต้องการใช้งาน**

**1.Univariate Forecasting**

```text
forecasting_univariate.ipynb
```

ใช้สำหรับการพยากรณ์ปริมาณก๊าซคาร์บอนไดออกไซด์โดยใช้ข้อมูลตัวแปรเดียว

---

**2.Multivariate Forecasting**

```text
forecasting_multivariate.ipynb
```

ใช้สำหรับการพยากรณ์ปริมาณก๊าซคาร์บอนไดออกไซด์โดยใช้ข้อมูลหลายตัวแปร

