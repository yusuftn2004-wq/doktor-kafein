# Doktor Kafein — Mobil Uygulama (Flutter)

Kafeinin **uyarıcı (uykusuzluk yapan) etkisinin ne zaman geçeceğini** tahmin eden,
gerçek kullanıcı için tasarlanmış sade bir mobil uygulama. Android, iOS, web ve
masaüstünde çalışır (Flutter multiplatform).

Bu proje, daha önce yazılan `kafein uyku app v0.2.html` demosunun **aynı
matematiksel modelini** kullanır; model `TESLIM_uyku_modeli.py` referansıyla
birebir aynıdır ve **değiştirilmemiştir**.

---

## 1) Gereksinimler (bir kez)

1. **Flutter SDK** (kararlı sürüm, 3.13 veya üstü önerilir)
   - Kurulum: https://docs.flutter.dev/get-started/install/windows
2. **Android Studio** (Android emülatörü ve SDK için)
   - "Flutter" ve "Dart" eklentilerini kur (Settings → Plugins).
3. Kurulumu doğrula:
   ```bash
   flutter doctor
   ```
   Çıkan eksikleri (Android lisansları vb.) tamamla:
   ```bash
   flutter doctor --android-licenses
   ```

> **Önemli — yol uyarısı:** Bu klasör OneDrive altında ve adında boşluk/Türkçe
> karakter var ("uyku app", "Masaüstü"). Android/Gradle derlemesi bazen bundan
> etkilenir. Sorun yaşarsan projeyi boşluksuz bir yola kopyala, örn:
> `C:\dev\doktor_kafein`, ve orada derle.

---

## 2) Projeyi çalıştırılabilir hale getir

Bu klasörde uygulamanın **kaynak kodu** (`lib/`, `pubspec.yaml`, `test/`) hazır.
Platform iskeletini (android/ios/web klasörleri) Flutter'a bir kez oluşturtman
gerekir. Proje klasöründe (`doktor_kafein`) terminal aç ve şunu çalıştır:

```bash
flutter create .
```

> `flutter create .` **var olan dosyaları silmez/değiştirmez**; yalnız eksik
> platform klasörlerini ekler. `lib/`, `pubspec.yaml` ve `test/` olduğu gibi
> kalır.

Sonra bağımlılıkları indir:

```bash
flutter pub get
```

---

## 3) Çalıştır

Bir emülatör aç (Android Studio → Device Manager) ya da telefonu USB ile bağla,
sonra:

```bash
flutter run
```

Android Studio'dan: projeyi aç → cihaz seç → yeşil **Run** düğmesi.

Web'de hızlı denemek için:
```bash
flutter run -d chrome
```

---

## 4) Modelin doğruluğunu test et

Matematiğin bozulmadığını doğrulayan birim testleri çalıştır:

```bash
flutter test
```

Hepsi geçmeli. Aynı doğrulama uygulama içinde **Gelişmiş görünüm** ekranının
altındaki "Model doğrulandı" rozetinde de görünür.

---

## Uygulama neler yapar?

**Ana ekran (sade):**
- **Kafein etkisi ne zaman geçer** — büyük saat + "erken–geç" tahmin aralığı.
- **Uyarıcı etkinin gücü grafiği** (A2A reseptör doluluğu) — eğri aşağı indikçe
  etki azalır; kırmızı bölge etkinin geçtiği aralık.
- **İçtiğin kahveler paneli** — saat + içecek türü; ekle/sil.
- **Uyku saati** ve **"Sonraki güne geç"** düğmesi.

**İlk açılışta** panelin üstünde adım adım bir **tanıtım turu** (spot ışığı +
baloncuk açıklamalar) çıkar. Sağ üstteki **soru işareti (?)** ile turu istediğin
an tekrar başlatabilirsin.

**Gelişmiş görünüm** (sağ üst ⚙ düğmesi): HTML demodaki tüm teknik paneller —
serum kafein grafiği, occ* eşikli doluluk grafiği, `k_kişi`/`t½`/`ke`/`V`
değerleri, ölçümler, **deney kontrolü** (gerçek metabolizma kaydırıcısı),
`k_kişi` öğrenme geçmişi ve model self-test rozeti. Bu ekran gözlem/test
içindir; ana ekranı kalabalıklaştırmaz.

---

## Kahve verisi hakkında (dürüstlük notu)

Kafein değerleri **Caffeine Informer**'ın yayınlanmış tablolarından alınmıştır:
- **Starbucks** (tüm menü)
- **Caffè Nero** (espresso bazlı + soğuk kahveler)

**EspressoLab, Kahve Dünyası ve Gloria Jean's** için içecek bazında güvenilir/
resmi kafein verisi bulunamadı. Değer **uydurulmadı**; bu zincirler eklenmedi.
Bu kahvecilerin içeceklerini "Elle gir" sekmesinden kafein miktarını yazarak
ekleyebilirsin (yaygın içecekler için hazır kısayollar da var).

---

## Dosya haritası

```
lib/
  main.dart                     Uygulama girişi, tema, yönlendirme
  model/
    caffeine_model.dart         MATEMATİKSEL ÇEKİRDEK — DEĞİŞTİRME
    self_test.dart              Model doğrulama (Python referansı ile birebir)
  data/
    coffee_menu.dart            Starbucks + Caffè Nero kafein tabloları
  state/
    app_state.dart              Oturum durumu ve akış (HTML'deki S nesnesi)
  util/
    theme.dart, format.dart     Renkler, saat biçimlendirme
  screens/
    onboarding_screen.dart      Profil + kişiselleştirme sorusu
    home_screen.dart            Sade ana ekran + tanıtım turu
    advanced_screen.dart        Gelişmiş / geliştirici görünümü
  widgets/
    caffeine_chart.dart         Grafik çizimi (CustomPainter)
    coach_mark.dart             Tanıtım turu (spot ışığı overlay)
    add_coffee_sheet.dart       Kahve ekleme paneli
    feedback_sheet.dart         "Dün nasıldı?" geri-dönüş paneli
    app_card.dart               Ortak kart / gösterge bileşenleri
test/
  model_test.dart               Modelin bozulmadığını doğrulayan testler
```

> **Kural:** `lib/model/caffeine_model.dart` içindeki denklemler, sabitler ve
> akış **değiştirilmemelidir**. Arayüz bu çekirdeği yalnızca **çağırır**.
