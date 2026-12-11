# GMT — Ground Maintenance Tool · Kurulum dosyaları

CAN / CCP 2.1 servis aracı GMT'nin Windows kurulum dosyaları. GMT dahili bir **sanal ECU** içerir; bir cihaza bağlı olmadan da bağlanma, canlı veri, kayıt, kalibrasyon ve yazılım güncelleme işlevleri denenebilir.

Kurulum dosyaları **[Releases](../../releases)** sayfasındadır.

## Hangi setup?
Üç setup aynı uygulamanın farklı derleyicilerle derlenmiş hâlleridir. İşlev olarak aynıdırlar; ayrı klasörlere kuruldukları için yan yana kurulabilirler.

| Setup | Derleyici | Kurulum yeri |
|---|---|---|
| `GMT-0.3.1-MinGW-setup.exe` | MinGW-w64 GCC 13.1.0 | `%LOCALAPPDATA%\Programs\GMT\MinGW` |
| `GMT-0.3.1-MSVC-setup.exe` | MSVC 2022 (19.44) | `%LOCALAPPDATA%\Programs\GMT\MSVC` |
| `GMT-0.3.1-LLVM-MinGW-setup.exe` | LLVM-MinGW Clang 17.0.6 | `%LOCALAPPDATA%\Programs\GMT\LLVM-MinGW` |

Hepsi Qt 6.8.3 ile derlenmiştir ve çalışması için gereken tüm dosyaları içerir (ek bir Qt ya da Visual C++ kurulumu gerekmez).

## Yönetici izni
Kurulum yönetici izni (UAC) istemez: program kullanıcı klasörüne kurulur, kısayollar yalnızca kuran kullanıcı için oluşturulur.

## Sistem gereksinimi
- Windows 10 veya Windows 11, 64 bit (x64)

## Kurulumdan sonra
- Başlat menüsü → **GMT (…)**: normal açılış
- **GMT (…) - sanal ECU ile otomatik**: açılışta sanal ECU'ya bağlanır ve veri akışını başlatır (`--auto`)
- Masaüstünde **GMT (…)** kısayolu
- Kaldırmak için Başlat menüsündeki **GMT (…) kaldır** ya da kurulum klasöründeki `GMTMaintenanceTool.exe`

Aynı anda yalnızca bir GMT'yi "otomatik" kısayolla açın (sanal CAN hattı paylaşılır).

## Sembol dosyaları
Release sayfasında her setup için bir `…-symbols.zip` vardır. Uygulamayı çalıştırmak için gerekmez; çökme/hata analizi içindir:
- MSVC ve LLVM-MinGW: `gmt.pdb` (Visual Studio / WinDbg)
- MinGW: `gmt.debug` (gdb)
- Hepsinde `gmt.map` (adres → fonksiyon eşlemesi) ve eşleşen `gmt.exe`'nin SHA256'sını veren `BENIOKU.txt`

## Not
Bu depo yalnızca kurulum dosyalarını ve sürüm notlarını içerir; kaynak kod burada değildir. Release sayfasındaki otomatik "Source code" arşivleri yalnızca bu README'yi içerir.
