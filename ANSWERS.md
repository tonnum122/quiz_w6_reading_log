# Quiz Q1 + Q2 · บันทึกการอ่าน

ชื่อ-สกุล นายกฤตชานนท์ ณ ปานแก้ว  
รหัสนักศึกษา 67116046  
จาก `lib/config.dart:2-10` หลักหน่วยคือ 6 จึงได้ minTitle = 3 + (6 % 3) = 3 และหลักสิบคือ 4 จึงได้ maxPages = 300 + 100 × (4 % 5) = 700

## A1 · Validation

`lib/validators.dart:3-10`

```dart
String? validateTitle(String? v) {
  final title = v?.trim() ?? '';
  if (title.isEmpty) return 'กรุณากรอกชื่อหนังสือ';
  if (title.length < minTitle) {
    return 'ชื่อต้องยาวอย่างน้อย $minTitle ตัวอักษร';
  }
  return null;
}
```

- ใน `screenshots/s2_error.png` ใส่ `"ab"` ยาว 2 ตัว ขาดไป 1 ตัว จึงขึ้น “ชื่อต้องยาวอย่างน้อย 3 ตัวอักษร” อีกช่องใส่ 701 ซึ่งเกิน 700 หน้า
- `"  abc  "` ผ่านพอดี เพราะบรรทัด 4 ตัดช่องว่างหัวท้ายก่อน บรรทัด 6 จึงเทียบความยาวของ `abc` ซึ่งเท่ากับ 3 พอดี แล้วคืน `null` ที่บรรทัด 9
- ช่องชื่อใช้ฟังก์ชันนี้ที่ `lib/screens/add_screen.dart:47` และก่อนบันทึกต้องผ่านการตรวจทั้งฟอร์มที่ `lib/screens/add_screen.dart:26`

## A2 · setState

ที่ `lib/screens/home_screen.dart:33` เรียก `setState(() => book.finished = true);`

ตอนทดลองเปลี่ยนเป็น `book.finished = true;` แล้วกด “อ่านจบแล้ว” ที่ The Little Prince หน้ารายการยังแสดง “อ่านจบ 0/3 เล่ม” ชื่อเล่มที่สองยังไม่ขีดฆ่า และยังเป็นไอคอนหนังสือ แม้ค่าของเล่มนั้นเปลี่ยนแล้ว เพราะการกำหนดค่าอย่างเดียวไม่ได้บอก Flutter ให้สร้าง Home ใหม่ จอจึงอาจค้างจนกว่าจะมีเหตุให้สร้างใหม่อีกครั้ง

เมื่อใส่ setState กลับแล้วทดสอบซ้ำ ตัวนับเป็น 1/3 ตาม `screenshots/s4_done.png` เพราะ Home นับเล่มที่ finished ใหม่ที่ `lib/screens/home_screen.dart:66-72` และใช้ค่านี้เลือกเส้นขีดฆ่ากับไอคอนที่ `lib/screens/home_screen.dart:49-56`

## A3 · รับผลลัพธ์จาก Add

`lib/screens/home_screen.dart:18-25`

```dart
  Future<void> _addBook() async {
    final added = await Navigator.push<Book>(
      context,
      MaterialPageRoute(builder: (_) => const AddScreen()),
    );
    if (!mounted || added == null) return;
    setState(() => _books.add(added));
  }
```

เมื่อกดบันทึกผ่านฟอร์ม Add จะส่ง Book กลับที่ `lib/screens/add_screen.dart:31` แต่ถ้ากด Back จะได้ `null` เงื่อนไข `added == null` ที่ `lib/screens/home_screen.dart:23` ทำให้ออกจากฟังก์ชันก่อนเพิ่มเล่มที่บรรทัด 24

ช่วงที่รอผลจากหน้า Add อาจมีการนำ Home ออกจาก widget tree ได้ จึงเช็ก `mounted` หลัง await ที่บรรทัด 23 ด้วย ถ้า State ถูก dispose ไปแล้วจะไม่เรียก setState

## A4 · ข้อมูลระหว่างหน้า

- แตะแถวแล้ว Home ส่ง Book ของแถวนั้นผ่าน constructor `DetailScreen(book: book)` ที่ `lib/screens/home_screen.dart:27-31` โดย Detail รับไว้ที่ `lib/screens/detail_screen.dart:6-8`
- เมื่อกด “อ่านจบแล้ว” หน้า Detail ส่งค่า bool คือ `true` กลับด้วย `Navigator.pop(context, true)` ที่ `lib/screens/detail_screen.dart:23-25` จากนั้น Home ตรวจผลและแก้เฉพาะเล่มที่เปิดที่ `lib/screens/home_screen.dart:32-33`
- เจ้าของรายการคือ `_HomeScreenState` ที่ `lib/screens/home_screen.dart:15-16` ถ้าเก็บไว้ใน AddScreen เมื่อปิดหน้านั้น State ของฟอร์มจะถูกทำลาย เปิดครั้งถัดไปจะได้ State ใหม่ จึงให้ Add ส่งกลับทีละเล่ม แล้วให้ Home เก็บรายการและนับยอด
- `lib/screens/add_screen.dart:19-23` เรียก `_title.dispose()` และ `_pages.dispose()` ก่อน `super.dispose()`

## การใช้ AI และแหล่งข้อมูล

- ใช้ Starter, README และ Quiz_W6_Practical_TH.pdf ร่วมกับ ChatGPT (Codex) เพื่อช่วยเขียน P1–P6 ออกแบบการทดสอบ เก็บภาพจาก Flutter Widget Test และร่างคำตอบ A1–A4 พร้อมตรวจเลขบรรทัด
- การตรวจที่ทำผ่าน AI และ Flutter Test ครอบคลุมค่าขอบเขต การกด Back ชื่อยาว และการทดลองถอดแล้วใส่ setState กลับ ภาพทั้งสี่มาจากการรันแอปในชุดทดสอบ
- ผมลองรันแอปบน Chrome ด้วยตัวเอง เพิ่มหนังสือ 3 เล่ม แล้วกด “อ่านจบแล้ว” ที่เล่มแรก พอกลับมาหน้า Home ตัวนับขึ้นว่า “อ่านจบ 1/3 เล่ม” ชื่อเล่มแรกมีเส้นขีดฆ่าและไอคอนเปลี่ยนเป็นเครื่องหมายถูก ส่วนอีกสองเล่มยังเป็นรูปหนังสือ
