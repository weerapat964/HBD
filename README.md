<!DOCTYPE html>
<html lang="th">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Happy Day 💖</title>

<style>
    body {
        margin: 0;
        font-family: 'Segoe UI', sans-serif;
        background: linear-gradient(135deg, #ff9a9e, #fad0c4);
        text-align: center;
        color: white;
    }

    .container {
        padding: 40px 20px;
    }

    h1 {
        font-size: 3em;
        animation: float 3s infinite;
    }

    p {
        font-size: 1.2em;
        max-width: 500px;
        margin: auto;
    }

    img {
        width: 250px;
        border-radius: 20px;
        margin-top: 20px;
        box-shadow: 0 10px 20px rgba(0,0,0,0.3);
    }

    button {
        margin-top: 30px;
        padding: 15px 25px;
        border: none;
        border-radius: 30px;
        background: white;
        color: #ff4b5c;
        font-size: 1.1em;
        cursor: pointer;
        transition: 0.3s;
    }

    button:hover {
        transform: scale(1.1);
        background: #ffe0e6;
    }

    @keyframes float {
        0% { transform: translateY(0); }
        50% { transform: translateY(-10px); }
        100% { transform: translateY(0); }
    }

    .sparkle {
        position: fixed;
        width: 10px;
        height: 10px;
        background: white;
        border-radius: 50%;
        animation: sparkleAnim 1s linear forwards;
    }

    @keyframes sparkleAnim {
        to {
            transform: translateY(-100px) scale(0);
            opacity: 0;
        }
    }
</style>

</head>
<body>

<div class="container">
    <h1>Happy Day 💖</h1>

    <p>
        ขอให้วันนี้เป็นวันที่ดีที่สุดของคุณ 😊  
        เต็มไปด้วยรอยยิ้ม ความสุข และสิ่งดีๆ  
        ขอบคุณที่อยู่ด้วยกันเสมอ 💕
    </p>

    <!-- ใส่รูปตรงนี้ -->
    <img src="your-image.jpg" alt="happy">

    <br>
    <button onclick="showEffect()">กดเลย ✨</button>
</div>

<script>
function showEffect() {
    for (let i = 0; i < 30; i++) {
        let s = document.createElement("div");
        s.className = "sparkle";
        s.style.left = Math.random() * window.innerWidth + "px";
        s.style.top = Math.random() * window.innerHeight + "px";
        document.body.appendChild(s);

        setTimeout(() => {
            s.remove();
        }, 1000);
    }
}
</script>

</body>
</html>
