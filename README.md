# ระบบตรวจสอบสถานะเซิร์ฟเวอร์ (Server Status Monitor)

ระบบสำหรับตรวจสอบสถานะการเชื่อมต่อของเซิร์ฟเวอร์แบบ Real-time

## สมาชิกผู้พัฒนา
- นางสาวธัญพิชชา ประหลาดเนตร
 (รหัสนักศึกษา 6714952003)

## วิธีการติดตั้งและรันระบบ
1. Clone repository นี้ไปยังเครื่องคอมพิวเตอร์ของคุณ
2. ตั้งค่าเซิร์ฟเวอร์ที่ต้องการทดสอบใน `config/servers.json`
3. รันคำสั่ง:
   ```bash
   docker-compose up -d
ผลการทดสอบการทำงาน
ภาพแสดงสถานะระบบตอนปกติ (Online)
Server Online
<img width="1919" height="1016" alt="dashboard-online png" src="https://github.com/user-attachments/assets/f3887c68-380b-47ea-96a4-883b024e631d" />

ภาพแสดงสถานะระบบตอนจำลองการล่ม (Offline)
Server Offline ```
<img width="1919" height="1017" alt="dashboard-offline png" src="https://github.com/user-attachments/assets/083b4005-f383-49ae-b802-ea09245a5619" />
