<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Prakruti Resort | Vadodara</title>

<style>
body {
    margin: 0;
    font-family: Arial, Helvetica, sans-serif;
    line-height: 1.6;
    color: #333;
}

/* HEADER */
header {
    background: #2e7d32;
    padding: 1rem;
    position: sticky;
    top: 0;
    z-index: 100;
}

nav ul {
    list-style: none;
    display: flex;
    justify-content: center;
    padding: 0;
    margin: 0;
}

nav ul li {
    margin: 0 15px;
}

nav ul li a {
    color: #fff;
    text-decoration: none;
    font-weight: bold;
}

nav ul li a:hover {
    text-decoration: underline;
}

/* HERO SLIDER */
.hero {
    height: 420px;
    position: relative;
    overflow: hidden;
}

.hero img {
    width: 100%;
    height: 420px;
    object-fit: cover;
    position: absolute;
    animation: slide 15s infinite;
}

.hero img:nth-child(1) { animation-delay: 0s; }
.hero img:nth-child(2) { animation-delay: 5s; }
.hero img:nth-child(3) { animation-delay: 10s; }

@keyframes slide {
    0% { opacity: 0; }
    10% { opacity: 1; }
    30% { opacity: 1; }
    40% { opacity: 0; }
    100% { opacity: 0; }
}

.hero-title {
    position: relative;
    z-index: 2;
    text-align: center;
    margin-top: 150px;
}

.hero-title h1 {
    background: rgba(0,0,0,0.5);
    color: white;
    display: inline-block;
    padding: 15px 25px;
    border-radius: 8px;
}

/* SECTIONS */
section {
    padding: 2rem;
    max-width: 1100px;
    margin: auto;
}

h2 {
    color: #2e7d32;
    text-align: center;
    margin-bottom: 1rem;
}

/* FEATURES / BOXES */
.features {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 1rem;
}

.box {
    background: #f4f4f4;
    padding: 1rem;
    border-radius: 8px;
}

/* MAP */
.map {
    text-align: center;
    margin-top: 1.5rem;
}

/* GALLERY */
.gallery {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
    gap: 1.2rem;
}

.gallery img {
    width: 100%;
    height: 220px;
    object-fit: cover;
    border-radius: 10px;
    box-shadow: 0 4px 10px rgba(0,0,0,0.2);
}

/* REVIEWS */
#reviews .box {
    background: #fff;
    border-left: 5px solid #2e7d32;
}

/* CONTACT */
form {
    max-width: 600px;
    margin: auto;
}

form input, form textarea {
    width: 100%;
    padding: 10px;
    margin: 10px 0;
}

form button {
    background: #2e7d32;
    color: white;
    border: none;
    padding: 10px 20px;
    cursor: pointer;
}

/* FOOTER */
footer {
    background: #333;
    color: white;
    text-align: center;
    padding: 1rem;
    margin-top: 2rem;
}

/* WHATSAPP BUTTON */
.whatsapp-btn {
    position: fixed;
    bottom: 20px;
    right: 20px;
    background: #25D366;
    color: white;
    padding: 12px 18px;
    border-radius: 30px;
    text-decoration: none;
    font-weight: bold;
    box-shadow: 0 4px 8px rgba(0,0,0,0.3);
    z-index: 999;
}

.whatsapp-btn:hover {
    background: #1ebe5d;
}

/* MOBILE */
@media (max-width: 768px) {
    nav ul {
        flex-direction: column;
    }
    .hero-title h1 {
        font-size: 1.8rem;
    }
}
</style>
</head>

<body>

<header>
<nav>
<ul>
    <li><a href="#home">Home</a></li>
    <li><a href="#about">About</a></li>
    <li><a href="#facilities">Facilities</a></li>
    <li><a href="#gallery">Gallery</a></li>
    <li><a href="#reviews">Reviews</a></li>
    <li><a href="#contact">Contact</a></li>
</ul>
</nav>
</header>

<section id="home" class="hero">
    <img src="entrance.jpg" alt="Resort Entrance">
    <img src="pool.jpg" alt="Swimming Pool">
    <img src="room.jpg" alt="Luxury Room">

    <div class="hero-title">
        <h1>Prakruti Resort, Vadodara</h1>
    </div>
</section>

<section id="about">
<h2>About Prakruti Resort</h2>
<p>
Prakruti Resort is a peaceful and luxurious resort located on Guru Gobindsinhji Marg,
Chhani, Vadodara, Gujarat. Surrounded by greenery, it is an ideal destination for
family stays, weddings, corporate events, and weekend getaways.
</p>

<div class="map">
<iframe
src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3671.8563529505814!2d73.1673198!3d22.3524753"
width="100%" height="400" style="border:0;" allowfullscreen="" loading="lazy">
</iframe>
</div>
</section>

<section id="facilities">
<h2>Facilities & Amenities</h2>
<div class="features">
    <div class="box">✔ Comfortable Air-Conditioned Rooms</div>
    <div class="box">✔ Outdoor Swimming Pool</div>
    <div class="box">✔ Wedding & Banquet Halls</div>
    <div class="box">✔ Multi-Cuisine Restaurant</div>
    <div class="box">✔ Free Wi-Fi & Parking</div>
    <div class="box">✔ Garden & Outdoor Event Space</div>
</div>
</section>

<section id="gallery">
<h2>Gallery</h2>
<div class="gallery">
    <img src="entrance.jpg" alt="Resort Entrance">
    <img src="pool.jpg" alt="Swimming Pool">
    <img src="room.jpg" alt="Luxury Room">
</div>
</section>

<section id="reviews">
<h2>Guest Reviews</h2>
<div class="features">
    <div class="box">
        ⭐⭐⭐⭐⭐
        <p>“Beautiful resort with peaceful surroundings and amazing pool.”</p>
        <strong>– Rahul P.</strong>
    </div>
    <div class="box">
        ⭐⭐⭐⭐☆
        <p>“Clean rooms and perfect place for family functions.”</p>
        <strong>– Neha S.</strong>
    </div>
    <div class="box">
        ⭐⭐⭐⭐⭐
        <p>“Excellent hospitality and very supportive staff.”</p>
        <strong>– Amit K.</strong>
    </div>
</div>
<p style="text-align:center; margin-top:10px;">⭐ Rated 4.3/5 on Google</p>
</section>

<section id="contact">
<h2>Contact Us</h2>
<p><strong>Address:</strong> Guru Gobindsinhji Marg, Chhani, Vadodara, Gujarat</p>
<p><strong>Phone:</strong> +91 87330 33333</p>
<p><strong>Email:</strong> reservation@prakrutiresort.com</p>

<form>
    <input type="text" placeholder="Your Name" required>
    <input type="email" placeholder="Your Email" required>
    <textarea rows="5" placeholder="Your Message" required></textarea>
    <button type="submit">Send Message</button>
</form>
</section>

<footer>
<p>© 2026 Prakruti Resort, Vadodara. All Rights Reserved.</p>
</footer>

<a href="https://wa.me/918733033333" target="_blank" class="whatsapp-btn">
💬 Book on WhatsApp
</a>

<script>
document.querySelectorAll("nav a").forEach(link => {
    link.addEventListener("click", e => {
        e.preventDefault();
        document.querySelector(link.getAttribute("href"))
        .scrollIntoView({ behavior: "smooth" });
    });
});
</script>

</body>
</html>
