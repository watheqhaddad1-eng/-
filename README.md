# تطبيق تنبيهات الانتهاء - نسخة أندرويد

## المتطلبات (مرة واحدة)
1. تثبيت **Node.js** (النسخة LTS) من nodejs.org
2. تثبيت **Android Studio** من developer.android.com/studio

## الخطوات
Open a terminal in this folder and run:

```
npm install
npx cap add android
npx cap sync android
npx cap open android
```

ثم داخل Android Studio:
- انتظر حتى ينتهي Gradle من التحميل.
- من القائمة: **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
- ملف الـ APK يظهر في: `android/app/build/outputs/apk/debug/app-debug.apk`
- انقل الملف إلى الهاتف وثبّته (فعّل "تثبيت من مصادر غير معروفة" إذا طُلب).

## بعد أي تعديل على ملفات `www`
شغّل `npx cap sync android` ثم أعد بناء الـ APK.

## ملاحظات
- الإشعارات تُجدول يوميًا الساعة 9 صباحًا وتعمل حتى لو كان التطبيق مغلقًا.
- عدد المنتجات في الإشعار يُحدَّث عند كل تعديل داخل التطبيق.
- زر التصدير يحفظ ملف Excel ويفتح قائمة المشاركة في الأندرويد (يمكن حفظه في Drive أو إرساله عبر واتساب...).
- البيانات تُحفظ داخل التطبيق على الهاتف نفسه.
