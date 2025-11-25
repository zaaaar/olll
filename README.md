# Sedat Abi - Flutter Navigation Demo (Offline + Online)

Bu ZIP, Sedat abi'nin istediği özellikleri kapsayacak şekilde hazırlanmış bir **gelişmiş proje iskeleti**dir. Bu sürüm bir *tam ürün* değildir; birçok üretim bileşeni stub (yer tutucu) şeklindedir ama projeyi derleyip çalıştırabilirsin. Ayrıca Codemagic ile kolayca APK oluşturabilirsin.

## İçerik
- Flutter uygulama iskeleti (`lib/`)
- Offline map service stub (MBTiles entegrasyonu için yol gösterir)
- Routing service stub (online/offline mantığı için hook'lar)
- Yandex tarzı rota kartları UI
- Radar örnek CSV
- `codemagic.yaml` - Codemagic ile tek tıkta APK oluşturma

## Eksikler / Neler eklenmeli (üretim için)
1. **MBTiles dosyaları** (assets/mbtiles içine koy) — MapTiler veya Mobile Atlas Creator ile oluştur.
2. **Gerçek routing motoru**: OSRM, GraphHopper ya da HERE/Mapbox Navigation SDK. Offline routing için OSRM sunucusu veya GraphHopper JVM/Android entegrasyonu gerekir.
3. **Trafik verisi sağlayıcısı**: HERE / TomTom / Google (ücretli API anahtarları) — online trafikten yararlanmak için anahtar ekle.
4. **Radar & POI veritabanı**: `assets/radar/` içinde güncel DB ya da SQLite dosyası.
5. **3D bina stili**: MapLibre vector tiles ve style JSON dosyası.
6. **İzinler & Android manifest ayarları**: Gerçek cihazda GPS, internet, storage izinleri kontrolü.
7. **Keystore**: Release apksı imzalamak istersen keystore oluştur.

## Nasıl derlersin (en kolay yol - Codemagic)
1. GitHub'a bu repo'yu push et.
2. Codemagic hesabı oluştur 
3. GitHub repo'yu bağla
4. `build-android-release` workflow'u seç ve Build tuşuna bas
5. Build tamamlanınca APK indirilebilir olacak.

---

Hazır olduğunda ben bu projeyi **tam fonksiyonel** hale getirmek için şu adımları yapacağım:
- MBTiles entegrasyonu
- Offline routing (örnek OSRM/Routing lib) ekleme
- Trafik entegrasyonu (HERE/TomTom) - API anahtarı kullanıcıdan gerekecek
- Radar veritabanını SQLite'a taşıyıp uyarı sistemi kurma
- 3D bina + stil JSON ekleme
- Performans optimizasyonu

Sedat abi, şimdi ZIP'i indirip hemen Codemagic'e yükleyebilirsin. İstersen ben devam edip eksik parçalardan bazılarını (ör. MBTiles örneği, OSRM örnek config) ZIP içine ekleyeyim.
