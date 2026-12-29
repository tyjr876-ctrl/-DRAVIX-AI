# DRAVIX AI — AI CREATIVE UNIVERSE

Next.js + TypeScript + Tailwind، واجهة API على Node.js، قاعدة PostgreSQL، وعامل خلفي للتوليد وتصدير الفيديو.

## التشغيل بـ Docker
1. `cp .env.example .env` ثم عدّل `APP_SECRET` (نفّذ `openssl rand -hex 32`) و`ADMIN_EMAIL` و`ADMIN_PASSWORD` و`POSTGRES_PASSWORD` (حروف وأرقام فقط) و`APP_URL`.
2. `docker compose up -d --build`
3. افتح http://localhost:3000

## التشغيل بدون Docker
يلزم Node 22.9 أو أحدث، وPostgreSQL 14 أو أحدث، وffmpeg.

    cp .env.example .env        # عدّل القيم
    npm ci
    npm run db:setup            # ينشئ الجداول وحساب المدير
    npm run build
    npm start                   # الموقع
    npm run worker              # في نافذة ثانية، ضروري للتوليد والتصدير

## تفعيل الذكاء الاصطناعي (مدفوع)
لوحة التحكم ← المزودون: أضف مفتاح Replicate أو OpenAI أو fal. ثم النماذج ← «اختبار الاتصال».
أسماء حقول النماذج المضافة مسبقاً نقطة بداية ولم تُجرَّب على المزودين الحقيقيين. الاختبار يقارنها بمخطط Replicate الحي،
وإن ظهر خطأ فعدّل `mapping` و`options` للنموذج. راجع تكلفة المزود واضبط تكلفة الرصيد عليها قبل الإطلاق.
لا يوجد نموذج fal مضاف مسبقاً.

## خدمات اختيارية (.env)
- البريد: `SMTP_URL` (بدونه لا تصل رسائل التأكيد والاستعادة).
- Google: `GOOGLE_CLIENT_ID` و`GOOGLE_CLIENT_SECRET`، ورابط العودة `APP_URL/api/auth/google/callback`.
- التخزين: متغيرات `S3_*`، وإلا فعلى القرص المحلي.
- الدفع: `STRIPE_SECRET_KEY` و`STRIPE_WEBHOOK_SECRET`. وجّه الـ webhook إلى `APP_URL/api/stripe/webhook` بالأحداث:
  checkout.session.completed و checkout.session.async_payment_succeeded و invoice.paid و customer.subscription.deleted.

## قبل الإطلاق
- استخدم HTTPS خلف وكيل عكسي، واضبط `APP_URL` على النطاق نفسه، و`TRUST_PROXY=1`.
  بدون ذلك تكون حدود المعدل لكل العناوين مشتركة.
- فتح الموقع بعنوان يختلف عن `APP_URL` (مثلاً IP من الهاتف) يمنع تسجيل الدخول عمداً.
- خذ نسخاً احتياطية لقاعدة البيانات والملفات.
- راجع نصي الخصوصية والشروط قانونياً.

## حدود النسخة الحالية
- «Video Transformation» حالياً تمديد مقطع قصير. تغيير أسلوب الفيديو يحتاج نموذج v2v تضيفه من اللوحة.
- إزالة العناصر وتوسيع الصورة تتم بالوصف النصي، دون قناع مرسوم.
- 4K تظهر فقط إذا أضفتها لنموذج يدعمها.
- محرر الفيديو أساسي: انتقال التلاشي فقط، والمعاينة تقريبية (الملف المصدَّر هو المرجع).
- لا يوجد حذف ذاتي للحساب ولا فحص آلي لمحتوى المستخدمين.

## الاختبار
على قاعدة بيانات مؤقتة يحوي اسمها `test`، مع تشغيل الموقع والعامل بـ `ALLOW_HTTP_PROVIDERS=1`، ودون مفاتيح حقيقية:
`npm test` (20 اختباراً، بمزود محاكى). لا تضبط `ALLOW_HTTP_PROVIDERS` في الإنتاج.
