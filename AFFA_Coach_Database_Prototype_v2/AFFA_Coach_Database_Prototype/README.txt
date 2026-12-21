# AFFA Məşqçilərin Vahid Məlumat Bazası — prototip

## Açmaq
1. ZIP faylını çıxarın.
2. `index.html` faylını Chrome, Edge, Safari və ya Firefox-da açın.
3. Demo məlumatları ilə məşqçi siyahısını yoxlayın.

## Prototipdə işləyən imkanlar
- Məşqçi siyahısı, axtarış və kateqoriya/status filtrləri
- Yeni məşqçi əlavə etmək və məlumatı redaktə etmək
- Məşqçi profilinə baxmaq
- Lisenziya tarixini 3 il əsasında hesablamaq
- Lisenziyanı yeniləmək / kateqoriyanı dəyişmək
- Profili arxivə köçürmək və bərpa etmək
- CSV idxalı (nümunə sütun başlıqları ilə)
- CSV/Excel-də açıla bilən ixrac
- “＋ Sahə əlavə et” ilə istənilən vaxt xüsusi sütun yaratmaq (məsələn, ev ünvanı)
- Əlavə sütunları reyestrdə Excel kimi redaktə etmək və profildə görmək
- Sənəd faylı seçmək və adını profilə qeyd etmək

## Vacib məhdudiyyətlər
Bu, brauzerdə yoxlamaq üçün hazırlanmış lokal prototipdir, istehsal sistemi deyil.
Məlumatlar həmin brauzerin `localStorage` yaddaşında saxlanır. Başqa kompüterə sinxronizasiya olunmur.
Real OCR/AI, Google Forms/Sheets bağlantısı, SMS, e-mail, push bildirişləri, çoxadminli giriş, server bazası, faylların buludda saxlanması və audit tarixçəsi hələ qoşulmayıb.
Demo məlumatları uydurmadır. Real şəxsi məlumatları bu prototipə daxil etməyin.
Lisenziya tarixçəsi, dəqiq təqvim hesablaması, təkrar qeydlərin təsdiqi və təhlükəsizlik qaydaları istehsal versiyasında backend səviyyəsində hazırlanmalıdır.

## CSV import üçün nümunə başlıqlar
`ad,soyad,fin,telefon,kateqoriya,lisenziya nömrəsi,verilmə tarixi`
Tarix formatı: `YYYY-MM-DD`.
