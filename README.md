<!doctype html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Burger Mantap</title>
<style>
*{box-sizing:border-box}body{margin:0;font-family:Arial;background:#fff8ed;color:#292929}
header{background:#e6391f;color:white;text-align:center;padding:28px 15px}
header h1{margin:0;font-size:34px}header p{margin:8px 0 0}
main{max-width:1000px;margin:25px auto;padding:0 15px}
h2{text-align:center}.menu{display:grid;grid-template-columns:repeat(auto-fit,minmax(210px,1fr));gap:18px}
.card,.cart{background:white;border-radius:14px;padding:18px;box-shadow:0 3px 12px #0001}
.card{text-align:center}.emoji{font-size:65px}.card h3{margin:8px 0}
.price{font-weight:bold;color:#e6391f;font-size:19px}
button{border:0;border-radius:8px;padding:11px 15px;background:#f4a261;color:white;
font-weight:bold;cursor:pointer}button:hover{opacity:.85}
.cart{margin-top:28px}.item{display:flex;justify-content:space-between;border-bottom:1px solid #ddd;padding:9px 0}
.total{text-align:right;font-size:20px;font-weight:bold;margin:16px 0}
.order{width:100%;background:#25d366;font-size:16px}
input{width:100%;padding:12px;margin:6px 0 12px;border:1px solid #ddd;border-radius:7px}
footer{text-align:center;padding:25px;color:#777}
</style>
</head>
<body>
<header><h1>🍔 Burger Mantap</h1><p>Burger lezat, harga bersahabat!</p></header>

<main>
<h2>Menu Kami</h2>
<section class="menu" id="menu"></section>

<section class="cart">
<h2>Keranjang</h2>
<div id="cart">Keranjang masih kosong.</div>
<div class="total">Total: Rp <span id="total">0</span></div>
<input id="nama" placeholder="Nama pemesan">
<input id="alamat" placeholder="Alamat pengantaran">
<button class="order" onclick="pesan()">Pesan via WhatsApp</button>
</section>
</main>

<footer>© 2026 Burger Mantap</footer>

<script>
const produk=[
 {n:"Classic Burger",p:18000,e:"🍔"},
 {n:"Cheese Burger",p:23000,e:"🧀"},
 {n:"Beef Double Burger",p:32000,e:"🍔"},
 {n:"Chicken Burger",p:20000,e:"🍗"}
],keranjang=[];
const rupiah=n=>n.toLocaleString("id-ID");
document.getElementById("menu").innerHTML=produk.map((x,i)=>`
<div class="card"><div class="emoji">${x.e}</div><h3>${x.n}</h3>
<div class="price">Rp ${rupiah(x.p)}</div><br>
<button onclick="tambah(${i})">Tambah</button></div>`).join("");

function tambah(i){keranjang.push(produk[i]);tampil()}
function tampil(){
 if(!keranjang.length){cart.innerHTML="Keranjang masih kosong.";total.innerText=0;return}
 let jumlah=keranjang.reduce((a,x)=>a+x.p,0);
 cart.innerHTML=keranjang.map((x,i)=>`<div class="item">${x.n} - Rp ${rupiah(x.p)}
 <button onclick="hapus(${i})">Hapus</button></div>`).join("");
 total.innerText=rupiah(jumlah)
}
function hapus(i){keranjang.splice(i,1);tampil()}
function pesan(){
 let nama=document.getElementById("nama").value,alamat=document.getElementById("alamat").value;
 if(!nama||!alamat||!keranjang.length)return alert("Lengkapi data dan pilih menu terlebih dahulu.");
 let daftar=keranjang.map(x=>"- "+x.n+" (Rp "+rupiah(x.p)+")").join("%0A");
 let jumlah=keranjang.reduce((a,x)=>a+x.p,0);
 let teks=`Halo Burger Mantap,%0ASaya ${nama}.%0A%0APesanan:%0A${daftar}%0A%0ATotal: Rp ${rupiah(jumlah)}%0AAlamat: ${alamat}`;
 location.href="https://wa.me/6281234567890?text="+teks;
}
</script>
</body>
</html>
