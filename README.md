# LAYER BOT

<div dir="rtl">

## ما الجاهز الآن
- المرحلة 1: البوت، MongoDB، الأمران `/ping` و`/help`.
- المرحلة 2: الـ API وتسجيل الدخول عبر Discord.
- المرحلة 3: لوحة التحكم (الصفحة الرئيسية، اختيار السيرفر، Overview).
- باقي الأنظمة تظهر في القائمة مع رقم مرحلتها، ولا تعمل بعد.

## كيف يعمل (البنية)
- `bot/` يتصل بـ Discord ويكتب في قاعدة البيانات.
- `backend/` يتحقق من هويتك وصلاحياتك ويقرأ من القاعدة ومن Discord.
- `dashboard/` الموقع (React)، يكلم الـ backend فقط.
- `shared/` كود مشترك (قاعدة البيانات، السجلات).

</div>

```
layer-bot/
├── bot/        index.js, commands/, events/, handlers/, utils/
├── backend/    src/{server.js, app.js, routes, controllers, middleware, services}
├── dashboard/  src/{main.jsx, styles.css, pages, layouts, components, hooks, services}
├── shared/     src/{models, db, env.js, logger.js}
├── scripts/    deploy-commands.js, invite-url.js
├── .env.example
└── package.json
```

<div dir="rtl">

المكتبات: discord.js، mongoose، express، express-session، connect-mongo، helmet، express-rate-limit، pino، react، react-router-dom، vite، lucide-react. تُثبَّت كلها بأمر واحد.

## التشغيل على Windows خطوة بخطوة

### 1) البرامج
ثبّت Node.js (إصدار 22 LTS أو أحدث) من nodejs.org، ثم افتح PowerShell:

</div>

```powershell
node -v
```

<div dir="rtl">

### 2) الملفات
فك الضغط في `C:\layer-bot`. لا تحتاج إلى لصق أي ملف يدوياً.

</div>

```powershell
cd C:\layer-bot
npm install
copy .env.example .env
notepad .env
```

<div dir="rtl">

إذا ظهر خطأ "running scripts is disabled" فاكتب `npm.cmd` بدل `npm`.

### 3) قاعدة البيانات (MongoDB Atlas)
1. أنشئ حساباً في mongodb.com/atlas ثم Cluster مجاني.
2. من Database Access أنشئ مستخدماً بكلمة سر.
3. من Network Access أضف عنوانك (Add Current IP Address).
4. من Connect ثم Drivers انسخ الرابط، ضع كلمة السر فيه، وأضف `layerbot` قبل علامة `?`، ثم الصقه في `MONGODB_URI`.

### 4) Discord Developer Portal
من discord.com/developers/applications اضغط New Application:
- General Information: انسخ Application ID إلى `DISCORD_CLIENT_ID`.
- Bot: اضغط Reset Token وانسخه إلى `DISCORD_TOKEN`.
- OAuth2: انسخ Client Secret إلى `DISCORD_CLIENT_SECRET`.
- OAuth2 ثم Redirects: أضف بالضبط `http://localhost:5173/auth/callback` واحفظ.
- في Discord فعّل Developer Mode، ثم انقر يميناً على سيرفرك، Copy Server ID، وضعه في `DISCORD_GUILD_ID`.

لتوليد `SESSION_SECRET`:

</div>

```powershell
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

<div dir="rtl">

**لا تشارك ملف `.env` أو التوكن مع أي أحد.**

### 5) إضافة البوت وتسجيل الأوامر

</div>

```powershell
npm run invite
npm run deploy
```

<div dir="rtl">

افتح الرابط الذي يطبعه الأمر الأول وأضف البوت إلى سيرفرك.

### 6) التشغيل (ثلاث نوافذ PowerShell، وفي كل واحدة `cd C:\layer-bot`)

</div>

```powershell
npm start        # النافذة 1: البوت
npm run api      # النافذة 2: الـ API
npm run web      # النافذة 3: الموقع
```

<div dir="rtl">

ثم افتح `http://localhost:5173`.

### التحقق
- `npm test` يجب أن تنجح كل الاختبارات.
- `/ping` في Discord يعرض Database: Connected.
- في اللوحة تظهر حالة البوت Online.

## النشر (Render / Railway / VPS)
لم يُجرَّب النشر على استضافة حقيقية بعد؛ المراجعة الكاملة في المرحلة 10.
- أمر البناء: `npm install --include=dev && npm run build`
- خدمة الويب: `npm run api` (تقدّم الموقع والـ API معاً).
- خدمة ثانية تعمل دائماً للبوت: `npm start`
- المتغيرات: كل ما في `.env.example`، مع `NODE_ENV=production` و`DASHBOARD_URL=https://your-domain`.
- أضف `https://your-domain/auth/callback` إلى Redirects.
- على VPS ضع Nginx مع HTTPS أمام المنفذ، وشغّل العمليتين بـ pm2.

</div>
