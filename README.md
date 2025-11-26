# โปรไฟล์ วชิรวิทย์ พรหมอารักษ์

ไฟล์ในโปรเจกต์:

- `index.html` — หน้าโปรไฟล์ (ตอนนี้ใช้ Tailwind via CDN)
- `assets/logo.svg` — โลโก้โปรไฟล์สไตล์ล้ำสมัย

หมายเหตุ: ไฟล์ `styles.css` ได้ถูกย้ายออก/ลบแล้ว — รูปแบบถูกปรับเป็น Tailwind utilities ผ่าน CDN เพื่อให้ง่ายต่อการแก้ไขโดยไม่ต้องมีขั้นตอน build

วิธีดูหน้าเว็บ (เลือกวิธีใดวิธีหนึ่ง):

1) เปิดไฟล์โดยตรงในเบราว์เซอร์

   - ดับเบิลคลิก `index.html` หรือเปิดผ่านเบราว์เซอร์

2) รันเซิร์ฟเวอร์ท้องถิ่น (แนะนำเมื่อมี CORS หรือเช็กเส้นทาง)

PowerShell (ถ้ามี Python ติดตั้ง):

```powershell
cd "c:\Users\Lenovo\OneDrive\Desktop\MuYan"
python -m http.server 8000; # เปิด http://localhost:8000
```

หรือใช้ VS Code Live Server extension: เปิดโฟลเดอร์ แล้วคลิก "Go Live".

หากต้องการแก้ไข: ปรับไฟล์ `index.html` หรือ `assets/logo.svg` แล้วรีเฟรชหน้าเว็บ
