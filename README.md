# My Explorer

My Explorer, Windows için bir dosya yöneticisi. [Resmî sürümlerden indir](https://github.com/tlgozarslan/my-explorer-releases/releases/latest).

**Kaynak kodu nerede?** My Explorer şu anda ücretsiz dağıtılıyor; uygulamanın kaynak kodu yayımlanmıyor. Bu depoda Windows x64 kurulum paketleri, sürüm notları ve imzalı güncelleme bilgileri yer alıyor. GitHub’ın otomatik oluşturduğu “Source code” arşivleri uygulamanın değil, bu dağıtım deposunun dosyalarını içerir.

## İndirdiğim dosyayı nasıl kontrol ederim?

1. Resmî sürüm sayfasındaki **Assets** bölümünden `MyExplorer-Setup-…-x64.exe` dosyasını indir. Yanındaki `sha256:` değerini not et.
2. İndirilen dosyanın bulunduğu klasörde PowerShell aç. Örneğin 1.9.71 için:
   ```powershell
   Get-FileHash -Algorithm SHA256 -LiteralPath '.\MyExplorer-Setup-1.9.71-x64.exe'
   ```
3. Çıkan `Hash` değerini o sürümdeki **.exe** dosyasının değeriyle karşılaştır. Büyük/küçük harf fark etmez. Değerler farklıysa dosyayı çalıştırma.

Eşleşme, dosyanın yayımlanan paketle aynı olduğunu gösterir; bağımsız bir güvenlik denetimi değildir. Uygulamanın güncelleyicisi, sürüm bilgisi ile beklenen paket özetini içeren **manifestin imzasını** ve indirilen paketin özetini kontrol eder. Bu imza, Windows'un bir `.exe` dosyasının yayımlayıcısını doğrulamak için kullandığı **Authenticode** imzasından ayrıdır.

[1.9.71 sürüm notu ve doğrulama değerleri](docs/releases/1.9.71.md) · [Önceki sürümler](docs/releases) · [Dosya erişimi ve gizlilik](PRIVACY.md) · [Hata bildir](https://github.com/tlgozarslan/my-explorer-releases/issues/new/choose) · [Güvenlik bildirimleri](SECURITY.md)
