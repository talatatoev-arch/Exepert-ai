# EXPERT AI — boshlang‘ich loyiha

Ushbu loyiha uch tilli (o‘zbek/rus/ingliz) frontend, Supabase Auth ulash nuqtasi va xavfsiz server funksiyasi skeletini o‘z ichiga oladi.

## Hozir nimalar ishlaydi?
- Moslashuvchan premium interfeys.
- UZ / RU / EN til almashtirish.
- Text-to-video / image-to-video rejimlari.
- 35, 45, 60, 90 soniya davomiylik tanlovi; 35 soniyadan past qiymat bloklanadi.
- Supabase email/parol ro‘yxatdan o‘tish va kirish (kalitlar kiritilgach).

## Muhim cheklov
AI video generatsiyasi hali tayyor provayderga ulanmagan. Bu kod o‘z-o‘zidan video yaratmaydi. Haqiqiy generatsiya uchun video API kerak; bepul tariflar odatda limitli va 35+ soniyani bitta generatsiyada qo‘llamasligi mumkin. Agar provayder qisqa kliplar bersa, server tomonda bir nechta klipni birlashtirish talab etiladi. Hech qachon API secret kalitini `config.js` yoki boshqa brauzer fayliga qo‘ymang.

## 1. Supabase sozlash
1. Supabase-да loyiha yarating: https://supabase.com/dashboard
2. Project Settings → API bo‘limidan Project URL va anon/public key ni oling.
3. `config.js` faylidagi `YOUR_SUPABASE_PROJECT_URL` va `YOUR_SUPABASE_ANON_PUBLIC_KEY` qiymatlarini almashtiring.
4. Authentication → URL Configuration bo‘limida saytingiz manzilini Site URL va Redirect URLs ga qo‘shing.
5. Email tasdiqlash sozlamalarini tekshiring.

## 2. Saytni bepul internetga chiqarish (GitHub Pages)
1. https://github.com saytida hisob yarating va New repository bosing.
2. Repository nomini `expert-ai` qiling, Public tanlang.
3. Ushbu ZIP ichidagi fayllarni ochib, barcha fayllarni repository'ning bosh sahifasiga (root) yuklang. `index.html` eng yuqori papkada bo‘lsin.
4. Repository → Settings → Pages → Build and deployment bo‘limida Deploy from a branch tanlang.
5. Branch: `main`, folder: `/ (root)` qilib Save bosing.
6. Bir oz kuting; saytingiz `https://GITHUB-USERNAME.github.io/expert-ai/` manzilida ochiladi.

## 3. Google'da ko‘rinishi
1. Sayt internetga chiqqach, Google Search Console: https://search.google.com/search-console/ ga kiring.
2. URL-prefix property sifatida saytingiz URL manzilini qo‘shing va ko‘rsatmalarga muvofiq egalikni tasdiqlang.
3. URL Inspection orqali bosh sahifa manzilini tekshirib, Request indexing bosing.
4. Indekslash bir necha kun yoki undan ko‘proq vaqt olishi mumkin; Google chiqishni kafolatlamaydi.

## 4. AI video funksiyasini tugatish
Supabase Edge Function `supabase/functions/generate-video/index.ts` hozir xavfsiz placeholder. Uni tanlangan video provayder API hujjatiga ko‘ra to‘ldirish, provayder kalitini Supabase secrets ichida saqlash, foydalanuvchi limitlari va fayl saqlash siyosatini qo‘shish kerak. Provider 35+ soniya generatsiyani qo‘llashini alohida tekshiring.

## Eslatma
GitHub Pages statik frontend uchun. Supabase auth/backend alohida xizmat. Google'da indekslanish avtomatik va darhol bo‘lmaydi. GitHub Pages bepul rejada public repository talab qiladi; repository ichiga parol, maxfiy kalit yoki shaxsiy ma'lumot joylamang.
