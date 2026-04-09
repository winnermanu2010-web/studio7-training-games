# 🚀 คำแนะนำ Deploy ไปยัง Vercel แบบละเอียด

## วิธีที่ 1: Drag & Drop (ง่ายที่สุด - แนะนำสำหรับมือใหม่)

### ขั้นตอน:

1. **เปิดเว็บ Vercel**
   - ไปที่: https://vercel.com
   - คลิก "Sign Up" (สมัครฟรี)
   - เลือก "Continue with GitHub" หรือใช้ Email

2. **เข้าสู่ Dashboard**
   - หลัง Login จะเห็นหน้า Dashboard
   - คลิกปุ่ม "Add New..." ที่มุมขวาบน
   - เลือก "Project"

3. **Upload ไฟล์**
   - จะเห็นหน้า "Import Git Repository"
   - มองหาส่วน "Or, deploy a new Project from a template"
   - คลิก "Browse" หรือ ลากโฟลเดอร์ทั้งหมดมาวาง
   - เลือกไฟล์ทั้งหมดในโฟลเดอร์นี้:
     ✅ index.html
     ✅ customer-journey.html
     ✅ vercel.json
     ✅ studio7-logo.svg
     ✅ ไฟล์อื่นๆ ทั้งหมด

4. **ตั้งค่า Project**
   - Project Name: พิมพ์ชื่อที่ต้องการ เช่น "studio7-training"
   - Framework Preset: เลือก "Other"
   - Root Directory: ปล่อยว่างไว้ (ค่าเริ่มต้น)
   - คลิก "Deploy"

5. **รอ Deploy เสร็จ**
   - รอประมาณ 30-60 วินาที
   - จะเห็นข้อความ "Congratulations! 🎉"
   - จะได้ URL เช่น: https://studio7-training.vercel.app

6. **ทดสอบเว็บไซต์**
   - คลิกที่ URL ที่ได้
   - ทดสอบเกม Customer Journey
   - ทดสอบ Dashboard

---

## วิธีที่ 2: ใช้ Git + GitHub (สำหรับการอัพเดตอัตโนมัติ)

### ขั้นตอน:

1. **สร้าง GitHub Repository**
   - ไปที่ https://github.com
   - คลิก "New repository"
   - ตั้งชื่อ: "studio7-training-games"
   - เลือก "Public" หรือ "Private"
   - คลิก "Create repository"

2. **Push โค้ดขึ้น GitHub**
   เปิด Terminal ในโฟลเดอร์นี้ แล้วรันคำสั่ง:
   
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/studio7-training-games.git
   git push -u origin main
   ```

3. **Connect กับ Vercel**
   - ไปที่ https://vercel.com/dashboard
   - คลิก "Add New..." → "Project"
   - เลือก "Import Git Repository"
   - เลือก repository ที่สร้างไว้
   - คลิก "Import"
   - คลิก "Deploy"

4. **ผลลัพธ์**
   - ทุกครั้งที่ push code ใหม่ไป GitHub
   - Vercel จะ auto-deploy ให้อัตโนมัติ!

---

## 🔄 วิธีอัพเดตเว็บไซต์หลัง Deploy แล้ว

### ถ้าใช้วิธีที่ 1 (Drag & Drop):

**ตัวเลือก A: Redeploy ทั้งหมด**
1. ไปที่ https://vercel.com/dashboard
2. เลือก Project ของคุณ
3. คลิก "Deployments" tab
4. คลิก "..." ที่ deployment ล่าสุด
5. เลือก "Redeploy"

**ตัวเลือก B: Upload ไฟล์ใหม่**
1. แก้ไขไฟล์ในเครื่อง
2. ไปที่ Vercel Dashboard
3. คลิก "Add New..." → "Project"
4. Upload ไฟล์ใหม่ทับ (ใช้ชื่อ project เดิม)

### ถ้าใช้วิธีที่ 2 (Git):

แค่ push code ใหม่:
```bash
git add .
git commit -m "Update game"
git push
```
Vercel จะ deploy อัตโนมัติภายใน 1-2 นาที!

---

## 🎯 URL ที่จะได้

หลัง Deploy เสร็จ จะได้ URL 3 แบบ:

1. **Production URL** (ถาวร):
   - https://your-project-name.vercel.app
   - ใช้ URL นี้แชร์ให้คนอื่น

2. **Preview URL** (ชั่วคราว):
   - https://your-project-name-xxx.vercel.app
   - สำหรับทดสอบก่อน deploy จริง

3. **Custom Domain** (ถ้าต้องการ):
   - สามารถเชื่อม domain ของตัวเองได้
   - เช่น: https://training.studio7.com

---

## ✅ Checklist ก่อน Deploy

- [ ] ทดสอบเกมใน localhost แล้ว (http://localhost:8000)
- [ ] ตรวจสอบว่าไฟล์ทั้งหมดอยู่ในโฟลเดอร์
- [ ] มี vercel.json อยู่ในโฟลเดอร์
- [ ] ทดสอบ Dashboard & Leaderboard
- [ ] ทดสอบปุ่มเคลียร์คะแนน (รหัส: admin123)

---

## 🆘 แก้ปัญหา

**ปัญหา: หน้าเว็บไม่แสดง**
- ตรวจสอบว่ามีไฟล์ index.html
- ตรวจสอบ Console ใน Browser (F12)

**ปัญหา: เกมไม่ทำงาน**
- ตรวจสอบว่า customer-journey.html อยู่ในโฟลเดอร์เดียวกับ index.html
- ตรวจสอบ link ใน index.html

**ปัญหา: คะแนนไม่บันทึก**
- localStorage ทำงานปกติบน Vercel
- ตรวจสอบว่าเปิดเว็บด้วย HTTPS (ไม่ใช่ HTTP)

**ปัญหา: ต้องการเปลี่ยน URL**
- ไปที่ Project Settings → Domains
- เพิ่ม Custom Domain ได้ฟรี

---

## 📞 ติดต่อ

หากมีปัญหาในการ Deploy:
1. ดู Vercel Docs: https://vercel.com/docs
2. ดู Deployment Logs ใน Vercel Dashboard
3. ตรวจสอบ Console ใน Browser (F12)

---

## 🎉 เสร็จแล้ว!

หลัง Deploy เสร็จ คุณจะได้:
- ✅ เว็บไซต์ที่เข้าถึงได้จากทั่วโลก
- ✅ HTTPS ฟรี (ปลอดภัย)
- ✅ CDN ทั่วโลก (เร็ว)
- ✅ อัพเดตได้ไม่จำกัด
- ✅ ฟรีตลอดไป!

แชร์ URL ให้เพื่อนร่วมงานได้เลย! 🚀
