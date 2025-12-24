# bootstrap-5
bootstrap-5 ile web sitesi
<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Monster Gym - Sınırlarını Zorla</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/css/bootstrap.min.css" rel="stylesheet">
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.11.1/font/bootstrap-icons.css">
    <style>
        /* ÖZEL CSS AYARLARI */
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: #121212;
            color: #e0e0e0;
        }

        .text-theme { color: #ffc107; }

        .btn-theme {
            background-color: #ffc107;
            color: #000;
            font-weight: bold;
            border: none;
        }
        .btn-theme:hover {
            background-color: #e0a800;
            color: #000;
        }

        /* ARKA PLAN RESMİ EKLENEN KISIM */
        .hero-section {
            /* Buradaki URL kısmına kendi resminin adını yazabilirsin (Örn: 'arkaplan.jpg') */
            background: linear-gradient(rgba(0,0,0,0.65), rgba(0,0,0,0.65)), 
                        url('https://images.unsplash.com/photo-1534438327276-14e5300c3a48?q=80&w=2070'); 
            background-size: cover;
            background-position: center;
            background-repeat: no-repeat;
            height: 100vh;
            display: flex;
            align-items: center;
            border-bottom: 3px solid #ffc107;
        }

        .card {
            background-color: #1e1e1e;
            border: 1px solid #333;
            transition: transform 0.3s;
        }
        .card:hover {
            transform: translateY(-10px);
            border-color: #ffc107;
        }
        
        .navbar-brand span { color: #ffc107; }

        /* Yazıların resim üzerinde daha iyi durması için gölge */
        .hero-section h1 {
            text-shadow: 2px 4px 10px rgba(0,0,0,0.5);
        }
    </style>
</head>
<body>

    <nav class="navbar navbar-expand-lg navbar-dark bg-black fixed-top shadow">
        <div class="container">
            <a class="navbar-brand fw-bold fst-italic fs-3" href="#">Monster <span>GYM</span></a>
            <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarNav">
                <span class="navbar-toggler-icon"></span>
            </button>
            <div class="collapse navbar-collapse" id="navbarNav">
                <ul class="navbar-nav ms-auto text-uppercase fw-bold">
                    <li class="nav-item"><a class="nav-link active text-theme" href="#home">Ana Sayfa</a></li>
                    <li class="nav-item"><a class="nav-link" href="#programs">Programlar</a></li>
                    <li class="nav-item"><a class="nav-link" href="#trainers">Eğitmenler</a></li>
                    <li class="nav-item"><a class="nav-link" href="#membership">Üyelik</a></li>
                </ul>
                <a href="#membership" class="btn btn-theme ms-3 rounded-0 px-4">Bize Katıl</a>
            </div>
        </div>
    </nav>

    <header id="home" class="hero-section text-center">
        <div class="container">
            <h1 class="display-1 fw-bold text-uppercase text-white mb-3">Gücünü <span class="text-theme">Keşfet</span></h1>
            <p class="lead text-white mb-4 fs-4 fw-medium">Hayalindeki vücuda ulaşmak için yarını bekleme. Şimdi başla.</p>
            <div class="d-flex justify-content-center gap-2">
                <a href="#programs" class="btn btn-theme btn-lg px-5 py-3 rounded-0">Programları İncele</a>
                <a href="#membership" class="btn btn-outline-light btn-lg px-5 py-3 rounded-0">İletişime Geç</a>
            </div>
        </div>
    </header>

    <section id="programs" class="py-5 bg-black">
        <div class="container">
            <div class="text-center mb-5">
                <h2 class="fw-bold text-uppercase display-5 text-white">Antrenmanlar</h2>
                <div style="width: 60px; height: 3px; background-color: #ffc107; margin: 10px auto;"></div>
                <p class="text-muted">Hedefine uygun programı seç.</p>
            </div>
            <div class="row g-4">
                <div class="col-md-4">
                    <div class="card h-100">
                        <div class="card-body text-center p-5">
                            <i class="bi bi-heart-pulse fs-1 text-theme mb-3"></i>
                            <h4 class="card-title text-white">Cardio & Fitness</h4>
                            <p class="card-text text-secondary">Yağ yakımı ve kondisyon artırıcı yüksek tempolu antrenmanlar.</p>
                        </div>
                    </div>
                </div>
                <div class="col-md-4">
                    <div class="card h-100">
                        <div class="card-body text-center p-5">
                            <i class="bi bi-fire fs-1 text-theme mb-3"></i>
                            <h4 class="card-title text-white">Vücut Geliştirme</h4>
                            <p class="card-text text-secondary">Kas kütlesini artırmaya yönelik profesyonel ağırlık programları.</p>
                        </div>
                    </div>
                </div>
                <div class="col-md-4">
                    <div class="card h-100">
                        <div class="card-body text-center p-5">
                            <i class="bi bi-yin-yang fs-1 text-theme mb-3"></i>
                            <h4 class="card-title text-white">Yoga & Pilates</h4>
                            <p class="card-text text-secondary">Esneklik, denge ve zihinsel rahatlama için özel seanslar.</p>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <section id="trainers" class="py-5" style="background-color: #121212;">
        <div class="container">
            <div class="row align-items-center">
                <div class="col-md-6 mb-4 mb-md-0">
                    <img src="hhvhk.png" class="img-fluid border border-secondary" alt="Sporcu">
                </div>
                <div class="col-md-6 ps-md-5">
                    <h5 class="text-theme text-uppercase fw-bold">Neden Biz?</h5>
                    <h2 class="fw-bold text-white mb-4">Profesyonel Ekipman ve Uzman Kadro</h2>
                    <p class="text-secondary mb-4">
                        Monster Gym olarak sadece bir spor salonu değil, bir yaşam tarzı sunuyoruz. En son teknoloji ekipmanlar ve sertifikalı antrenörler ile hedefinize en kısa sürede ulaşın.
                    </p>
                    <ul class="list-unstyled text-white">
                        <li class="mb-2"><i class="bi bi-check-lg text-theme me-2"></i> Kişiye Özel Beslenme Programı</li>
                        <li class="mb-2"><i class="bi bi-check-lg text-theme me-2"></i> Hijyenik ve Geniş Alanlar</li>
                        <li class="mb-2"><i class="bi bi-check-lg text-theme me-2"></i> Ücretsiz Vücut Analizi</li>
                    </ul>
                </div>
            </div>
        </div>
    </section>

    <section id="membership" class="py-5 bg-black">
        <div class="container">
            <div class="row justify-content-center">
                <div class="col-lg-8">
                    <div class="p-5" style="background-color: #1e1e1e; border-top: 5px solid #ffc107;">
                        <h2 class="text-center text-white fw-bold mb-4">Ücretsiz Deneme Dersi Alın</h2>
                        <form>
                            <div class="row g-3">
                                <div class="col-md-6">
                                    <input type="text" class="form-control bg-dark text-white border-secondary p-3" placeholder="Adınız Soyadınız">
                                </div>
                                <div class="col-md-6">
                                    <input type="tel" class="form-control bg-dark text-white border-secondary p-3" placeholder="Telefon Numaranız">
                                </div>
                                <div class="col-12">
                                    <select class="form-select bg-dark text-white border-secondary p-3">
                                        <option selected>İlgilendiğiniz Program</option>
                                        <option value="1">Vücut Geliştirme</option>
                                        <option value="2">Kilo Verme</option>
                                        <option value="3">Özel Ders (PT)</option>
                                    </select>
                                </div>
                                <div class="col-12 mt-4">
                                    <button type="submit" class="btn btn-theme w-100 py-3 fw-bold text-uppercase">Şimdi Gönder</button>
                                </div>
                            </div>
                        </form>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <footer class="py-4 text-center text-white-50" style="background-color: #000; border-top: 1px solid #333;">
        <div class="container">
            <p class="mb-0">&copy; 2025 Monster Gym Fitness Club.</p>
        </div>
    </footer>

    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>
