<!doctype html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Lucidas Astronomy Community</title>
<script src="https://cdn.tailwindcss.com/3.4.17"></script>
<link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;700&family=Playfair+Display:wght@700&display=swap" rel="stylesheet">
<style>
body{
font-family:'DM Sans',sans-serif;
}
.heading-font{
font-family:'Playfair Display',serif;
}
.hero-section{
min-height:100vh;
}
.gallery-img{
transition:transform .3s;
}
.gallery-img:hover{
transform:scale(1.03);
}
.stamp{
transform:rotate(-8deg);
}
.messier-card.done{
border-color:rgba(245,158,11,.65);
background:rgba(245,158,11,.08);
}
.messier-photo{
aspect-ratio:4/3;
object-fit:cover;
}
.progress-bar{
transition:width .4s ease;
}
.mobile-menu{
transition:all .25s ease;
}
.calendar-event-day{
background:rgba(245,158,11,.15)!important;
border:1px solid rgba(245,158,11,.4);
}
.today-day{
outline:2px solid rgba(99,102,241,.7);
}
</style>
</head>
<body class="w-full bg-gray-950 text-white" style="background:#030712">
<header class="fixed top-0 w-full z-50 bg-gray-950/85 backdrop-blur-md border-b border-white/10">
<nav class="max-w-7xl mx-auto px-4 md:px-6 py-4 flex justify-between items-center gap-4">
<a href="#home" class="heading-font text-xl md:text-2xl">
Lucidas
</a>
<div class="hidden lg:flex gap-6 text-sm">
<a href="#about" class="text-gray-200 hover:text-amber-300">
소개
</a>
<a href="#events" class="text-gray-200 hover:text-amber-300">
이벤트
</a>
<a href="#gallery" class="text-gray-200 hover:text-amber-300">
갤러리
</a>
<a href="#messier" class="text-gray-200 hover:text-amber-300">
메시에 도장깨기
</a>
<a href="#board" class="text-gray-200 hover:text-amber-300">
게시판
</a>
</div>
<div class="flex items-center gap-2">
<button
type="button"
id="sky-btn"
class="text-sm px-4 py-2 rounded-full bg-amber-400/20 text-amber-300 border border-amber-400/30">
🌙 관측 조건
</button>
<button
type="button"
id="mobile-menu-btn"
class="lg:hidden text-xl px-3 py-2 rounded-lg bg-white/10">
☰
</button>
</div>
</nav>
<div
id="mobile-menu"
class="mobile-menu hidden lg:hidden border-t border-white/10 bg-gray-950/95">
<div class="px-6 py-4 flex flex-col gap-4 text-sm">
<a href="#about" class="mobile-link text-gray-200 hover:text-amber-300">
소개
</a>
<a href="#events" class="mobile-link text-gray-200 hover:text-amber-300">
이벤트
</a>
<a href="#gallery" class="mobile-link text-gray-200 hover:text-amber-300">
갤러리
</a>
<a href="#messier" class="mobile-link text-gray-200 hover:text-amber-300">
메시에 도장깨기
</a>
<a href="#board" class="mobile-link text-gray-200 hover:text-amber-300">
게시판
</a>
</div>
</div>
</header>
<div
id="sky-panel"
class="fixed top-20 right-4 md:right-6 z-40 hidden">
<div class="bg-gray-900 border border-white/20 rounded-2xl p-6 w-80 shadow-2xl">
<div class="flex justify-between items-center mb-4">
<h4 class="heading-font">
오늘의 관측 조건
</h4>
<button
type="button"
id="close-sky-btn">
✕
</button>
</div>
<div class="space-y-4">
<div>
<div class="flex justify-between mb-2">
<span>
구름량
</span>
<span
id="cloud-percent"
class="text-amber-300">
확인 중...
</span>
</div>
<div class="w-full bg-white/10 rounded-full h-2">
<div
id="cloud-bar"
class="h-full bg-amber-400 rounded-full"
style="width:0%">
</div>
</div>
</div>
<div
id="index-display"
class="text-2xl font-bold text-center py-4 rounded-lg bg-orange-500/10">
⏳ 확인 중
</div>
<p
id="index-description"
class="text-sm text-gray-400">
현재 관측 조건을 확인하고 있습니다.
</p>
</div>
</div>
</div>
<main>
<section
id="home"
class="hero-section relative flex items-center justify-center overflow-hidden">
<canvas id="starry-canvas" class="absolute inset-0 w-full h-full pointer-events-none z-0"></canvas>
<div
class="absolute inset-0 bg-gradient-to-b from-gray-950/40 via-transparent to-gray-950 z-1">
</div>
<div class="relative z-10 text-center px-6">
<h2 class="heading-font text-6xl md:text-8xl mb-4">
Lucidas
</h2>
<p class="text-lg md:text-xl text-indigo-200">
루시다처럼 가장 밝게 빛나리
</p>
</div>
</section>
<section id="about" class="py-24 px-6">
<div class="max-w-6xl mx-auto grid md:grid-cols-2 gap-12 items-center">
<img
class="rounded-2xl w-full h-80 object-cover"
src="https://images.pexels.com/photos/2034892/pexels-photo-2034892.jpeg?auto=compress&cs=tinysrgb&w=800"
alt="Night sky">
<div>
<h3 class="heading-font text-3xl mb-4 text-indigo-100">
우리 커뮤니티 소개
</h3>
<p class="leading-relaxed text-indigo-200/80">
밤하늘을 사랑하는 사람들이 모여 별자리, 행성, 은하에 대한 관측 경험을 나누는 공간입니다.
초보자부터 전문가까지 모두 환영합니다.
</p>
</div>
</div>
</section>
<section id="events" class="py-24 px-6 bg-slate-900">
<div class="max-w-6xl mx-auto grid md:grid-cols-2 gap-12 items-center">
<div>
<h3 class="heading-font text-3xl mb-4">
다가오는 관측 이벤트
</h3>
<p class="leading-relaxed text-indigo-200/80 mb-6">
2026년 주요 천문 현상과 관측 이벤트를 확인해보세요.
</p>
<button
type="button"
id="calendar-btn"
class="px-6 py-3 rounded-full bg-amber-500 text-gray-900 font-semibold">
천문달력 보러가기
</button>
</div>
<img
class="rounded-2xl w-full h-80 object-cover"
src="https://images.pexels.com/photos/1906658/pexels-photo-1906658.jpeg?auto=compress&cs=tinysrgb&w=800"
alt="Night sky">
</div>
</section>
<section id="gallery" class="py-24 px-6">
<h3 class="heading-font text-3xl text-center mb-8 text-indigo-100">
천체 갤러리
</h3>
<div class="max-w-3xl mx-auto mb-10 bg-white/5 border border-white/10 rounded-2xl p-6 space-y-4">
<input
id="gallery-title"
maxlength="30"
class="w-full bg-white/10 border border-white/10 rounded-lg px-4 py-2 outline-none text-sm placeholder-white/40"
placeholder="사진 제목을 입력하세요">
<div class="flex items-center gap-3">
<input
id="gallery-file-input"
type="file"
accept="image/*"
class="hidden">
<button
type="button"
id="gallery-select-btn"
class="px-4 py-2 rounded-lg bg-white/10 border border-white/10 text-sm">
📷 사진 선택
</button>
<span
id="gallery-file-name"
class="text-xs text-gray-400">
</span>
</div>
<div id="gallery-preview" class="hidden">
<img
id="gallery-preview-img"
class="w-24 h-24 object-cover rounded-lg">
</div>
<button
type="button"
id="gallery-submit-btn"
class="px-6 py-2 rounded-full bg-amber-500 text-gray-900 font-semibold text-sm">
갤러리에 등록
</button>
</div>
<div
id="gallery-grid"
class="max-w-6xl mx-auto grid grid-cols-1 md:grid-cols-3 gap-6">
</div>
</section>
<section
id="messier"
class="py-24 px-4 md:px-6 bg-slate-950 border-y border-white/10">
<div class="max-w-7xl mx-auto">
<div class="text-center mb-10">
<h3 class="heading-font text-4xl md:text-5xl text-amber-100 mb-4">
메시에 도장깨기
</h3>
<p class="text-gray-400 max-w-2xl mx-auto">
M1부터 M110까지 직접 관측한 천체의 사진을 등록하세요.
사진을 등록하면 해당 천체에 관측 도장이 찍힙니다.
</p>
</div>
<div
class="bg-white/5 border border-white/10 rounded-2xl p-5 md:p-7 mb-8">
<div class="flex flex-col md:flex-row justify-between gap-6 mb-5">
<div>
<p class="text-sm text-gray-400">
관측 진행률
</p>
<p
id="messier-count"
class="text-3xl font-bold text-amber-300">
0 / 110
</p>
</div>
<div
id="master-badge"
class="hidden self-start px-4 py-2 rounded-full border border-amber-400/50 bg-amber-400/10 text-amber-300 font-semibold">
🏆 메시에 마스터 달성!
</div>
</div>
<div class="w-full h-4 bg-white/10 rounded-full overflow-hidden">
<div
id="messier-progress"
class="progress-bar h-full bg-gradient-to-r from-amber-500 to-orange-400"
style="width:0%">
</div>
</div>
<div class="flex flex-col md:flex-row gap-3 mt-6">
<input
id="messier-search"
class="flex-1 bg-white/10 border border-white/10 rounded-lg px-4 py-3 text-white placeholder-white/40 outline-none focus:ring-2 focus:ring-amber-400/50"
placeholder="M31 또는 안드로메다 검색">
<select
id="messier-filter"
class="bg-gray-900 border border-white/10 rounded-lg px-4 py-3 text-white">
<option value="all">
전체
</option>
<option value="done">
관측 완료
</option>
<option value="todo">
미관측
</option>
</select>
<button
type="button"
id="messier-reset"
class="px-5 py-3 rounded-lg bg-red-500/10 border border-red-400/30 text-red-300">
전체 기록 초기화
</button>
</div>
</div>
<div
id="messier-grid"
class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-5">
</div>
</div>
</section>
<section id="board" class="py-24 px-6">
<div class="max-w-3xl mx-auto">
<h3 class="heading-font text-3xl text-center mb-8 text-indigo-100">
커뮤니티 게시판
</h3>
<form
id="post-form"
class="mb-10 bg-white/5 border border-white/10 rounded-2xl p-6 space-y-4">
<input
id="nickname-input"
maxlength="20"
class="w-full bg-white/10 border border-white/10 rounded-lg px-4 py-2 outline-none"
placeholder="닉네임">
<textarea
id="message-input"
rows="3"
maxlength="500"
class="w-full bg-white/10 border border-white/10 rounded-lg px-4 py-2 outline-none resize-none"
placeholder="메시지를 입력하세요">
</textarea>
<div class="flex items-center gap-3">
<input
id="image-input"
type="file"
accept="image/*"
class="hidden">
<button
type="button"
id="upload-btn"
class="px-4 py-2 rounded-lg bg-white/10 border border-white/10">
📷 사진 선택
</button>
<span
id="image-name"
class="text-xs text-gray-400">
</span>
</div>
<div id="image-preview" class="hidden">
<img
id="preview-img"
class="w-24 h-24 object-cover rounded-lg">
</div>
<button
type="submit"
class="px-6 py-2 rounded-full bg-amber-500 text-gray-900 font-semibold">
게시하기
</button>
</form>
<div
id="messages-list"
class="space-y-4">
</div>
<p
id="empty-board"
class="text-center text-gray-500 py-8">
아직 게시물이 없습니다. 첫 번째 글을 작성해보세요!
</p>
</div>
</section>
</main>
<footer
class="border-t border-white/10 py-8 text-center text-gray-500">
© 2026 Lucidas. All rights reserved.
</footer>
<div
id="calendar-modal"
class="fixed z-50 hidden inset-0 bg-black/70 backdrop-blur-sm items-center justify-center p-4">
<div
class="bg-gray-900 border border-white/20 rounded-2xl p-6 w-full max-w-2xl max-h-[90vh] overflow-y-auto">
<div class="flex justify-between items-center mb-6">
<h4 class="heading-font text-2xl">
2026 천문달력
</h4>
<button
type="button"
id="close-calendar-btn">
✕
</button>
</div>
<div class="flex justify-between items-center mb-6">
<button
type="button"
id="prev-month-btn"
class="px-3 py-2 bg-white/10 rounded">
‹
</button>
<span
id="calendar-month-display"
class="font-semibold">
</span>
<button
type="button"
id="next-month-btn"
class="px-3 py-2 bg-white/10 rounded">
›
</button>
</div>
<div
id="calendar-days"
class="grid grid-cols-7 gap-2 mb-8">
</div>
<div
id="calendar-events-list"
class="space-y-4">
</div>
</div>
</div>
<input
id="messier-file-input"
type="file"
accept="image/*"
class="hidden">
<script>
const canvas = document.getElementById('starry-canvas');
const ctx = canvas.getContext('2d');
let width, height;
let stars = [];

function initCanvas() {
width = canvas.width = window.innerWidth;
height = canvas.height = window.innerHeight;
stars = [];
const count = Math.floor((width * height) / 4000);
for (let i = 0; i < count; i++) {
stars.push({
x: Math.random() * width,
y: Math.random() * height,
radius: Math.random() * 1.5 + 0.5,
alpha: Math.random(),
delta: Math.random() * 0.02 + 0.005
});
}
}

function animateStars() {
ctx.clearRect(0, 0, width, height);
ctx.fillStyle = '#ffffff';
stars.forEach(star => {
star.alpha += star.delta;
if (star.alpha > 1 || star.alpha < 0.2) {
star.delta = -star.delta;
}
ctx.globalAlpha = star.alpha;
ctx.beginPath();
ctx.arc(star.x, star.y, star.radius, 0, Math.PI * 2);
ctx.fill();
});
requestAnimationFrame(animateStars);
}

window.addEventListener('resize', initCanvas);
initCanvas();
animateStars();

const DEFAULT_GALLERY = [
{ title: '보름달', image: 'https://images.pexels.com/photos/47367/full-moon-moon-bright-sky-47367.jpeg?auto=compress&cs=tinysrgb&w=800', date: '2026-08-01' },
{ title: '오리온 대성운', image: 'https://images.pexels.com/photos/816608/pexels-photo-816608.jpeg?auto=compress&cs=tinysrgb&w=800', date: '2026-08-05' },
{ title: '목성', image: 'https://images.pexels.com/photos/12498752/pexels-photo-12498752.jpeg?auto=compress&cs=tinysrgb&w=800', date: '2026-08-10' },
{ title: '은하수 밤하늘', image: 'https://images.pexels.com/photos/1229042/pexels-photo-1229042.jpeg?auto=compress&cs=tinysrgb&w=1920', date: '2026-08-11' },
{ title: '별빛 밤하늘', image: 'https://images.pexels.com/photos/2034892/pexels-photo-2034892.jpeg?auto=compress&cs=tinysrgb&w=800', date: '2026-08-12' }
];

let userGallery = [];
try {
userGallery = JSON.parse(localStorage.getItem('lucidas_gallery') || '[]') || [];
} catch {
userGallery = [];
}

let galleryImageTemp = null;
const galleryFileInput = document.getElementById('gallery-file-input');
const gallerySelectBtn = document.getElementById('gallery-select-btn');
const galleryFileName = document.getElementById('gallery-file-name');
const galleryPreview = document.getElementById('gallery-preview');
const galleryPreviewImg = document.getElementById('gallery-preview-img');
const gallerySubmitBtn = document.getElementById('gallery-submit-btn');
const galleryTitle = document.getElementById('gallery-title');
const galleryGrid = document.getElementById('gallery-grid');

gallerySelectBtn.onclick = () => galleryFileInput.click();

galleryFileInput.onchange = async (e) => {
const f = e.target.files[0];
if (!f) return;
if (!f.type.startsWith('image/')) {
alert('이미지 파일만 선택할 수 있습니다.');
return;
}
try {
galleryImageTemp = await compressImage(f, 1200, 0.78);
galleryFileName.textContent = f.name;
galleryPreviewImg.src = galleryImageTemp;
galleryPreview.classList.remove('hidden');
} catch {
alert('사진을 처리하지 못했습니다.');
}
};

function renderGallery() {
galleryGrid.innerHTML = '';
const allItems = [...userGallery, ...DEFAULT_GALLERY];

const shuffled = [...allItems].sort(() => 0.5 - Math.random());
const selectedItems = shuffled.slice(0, 3);

selectedItems.forEach((item) => {
const userIndex = userGallery.indexOf(item);
const isUserItem = userIndex !== -1;

const card = document.createElement('article');
card.className = 'bg-white/5 border border-white/10 rounded-2xl overflow-hidden flex flex-col justify-between';

card.innerHTML = '<div class="overflow-hidden"><img class="gallery-img w-full h-64 object-cover" src="' + item.image + '" alt="' + item.title + '"><div class="p-4 flex justify-between items-center"><h4 class="font-semibold text-lg text-indigo-100">' + item.title + '</h4><span class="text-xs text-amber-300 bg-amber-400/10 px-2.5 py-1 rounded-full border border-amber-400/20">' + item.date + '</span></div></div>' + (isUserItem ? '<div class="px-4 pb-4"><button type="button" class="delete-gallery-item text-xs text-red-300">삭제</button></div>' : '');

if (isUserItem) {
card.querySelector('.delete-gallery-item').onclick = () => {
userGallery.splice(userIndex, 1);
try {
localStorage.setItem('lucidas_gallery', JSON.stringify(userGallery));
} catch {}
renderGallery();
};
}

galleryGrid.appendChild(card);
});
}

gallerySubmitBtn.onclick = () => {
const title = galleryTitle.value.trim() || '관측 사진';
if (!galleryImageTemp) {
alert('사진을 선택해주세요.');
return;
}

const today = new Date();
const dateStr = today.getFullYear() + '-' + String(today.getMonth() + 1).padStart(2, '0') + '-' + String(today.getDate()).padStart(2, '0');

userGallery.unshift({
title: title,
image: galleryImageTemp,
date: dateStr
});

try {
localStorage.setItem('lucidas_gallery', JSON.stringify(userGallery));
} catch {
userGallery.shift();
alert('저장 공간이 부족합니다.');
return;
}

galleryTitle.value = '';
galleryFileInput.value = '';
galleryImageTemp = null;
galleryFileName.textContent = '';
galleryPreview.classList.add('hidden');

renderGallery();
};

renderGallery();

const MESSIER_NAMES=[
['M1','게 성운','Crab Nebula'],
['M2','물병자리 구상성단','Aquarius Globular Cluster'],
['M3','사냥개자리 구상성단','Canes Venatici Globular Cluster'],
['M4','전갈자리 구상성단','Scorpius Globular Cluster'],
['M5','뱀자리 구상성단','Serpens Globular Cluster'],
['M6','나비 성단','Butterfly Cluster'],
['M7','프톨레마이오스 성단','Ptolemy Cluster'],
['M8','석호 성운','Lagoon Nebula'],
['M9','전갈자리 구상성단','Scorpius Globular Cluster'],
['M10','뱀주인자리 구상성단','Ophiuchus Globular Cluster'],
['M11','야생오리 성단','Wild Duck Cluster'],
['M12','뱀주인자리 구상성단','Ophiuchus Globular Cluster'],
['M13','헤라클레스 대성단','Great Hercules Cluster'],
['M14','뱀주인자리 구상성단','Ophiuchus Globular Cluster'],
['M15','페가수스 구상성단','Pegasus Globular Cluster'],
['M16','독수리 성운','Eagle Nebula'],
['M17','오메가 성운','Omega Nebula'],
['M18','작은 성단','Small Star Cluster'],
['M19','뱀주인자리 구상성단','Ophiuchus Globular Cluster'],
['M20','삼렬 성운','Trifid Nebula'],
['M21','산개성단','Open Cluster'],
['M22','궁수자리 구상성단','Sagittarius Cluster'],
['M23','산개성단','Open Cluster'],
['M24','궁수자리 별구름','Sagittarius Star Cloud'],
['M25','산개성단','Open Cluster'],
['M26','산개성단','Open Cluster'],
['M27','아령 성운','Dumbbell Nebula'],
['M28','궁수자리 구상성단','Sagittarius Cluster'],
['M29','산개성단','Open Cluster'],
['M30','염소자리 구상성단','Capricornus Cluster'],
['M31','안드로메다 은하','Andromeda Galaxy'],
['M32','안드로메다 왜소타원은하','Andromeda Satellite Galaxy'],
['M33','삼각형자리 은하','Triangulum Galaxy'],
['M34','산개성단','Open Cluster'],
['M35','쌍둥이자리 산개성단','Gemini Cluster'],
['M36','마차부자리 산개성단','Auriga Cluster'],
['M37','마차부자리 산개성단','Auriga Cluster'],
['M38','불가사리 성단','Starfish Cluster'],
['M39','백조자리 산개성단','Cygnus Cluster'],
['M40','윈네케 4','Winnecke 4'],
['M41','큰개자리 산개성단','Canis Major Cluster'],
['M42','오리온 대성운','Orion Nebula'],
['M43','드 마이란 성운','De Mairan Nebula'],
['M44','프레세페 성단','Beehive Cluster'],
['M45','플레이아데스 성단','Pleiades'],
['M46','고물자리 산개성단','Puppis Cluster'],
['M47','고물자리 산개성단','Puppis Cluster'],
['M48','바다뱀자리 산개성단','Hydra Cluster'],
['M49','처녀자리 타원은하','Virgo Elliptical Galaxy'],
['M50','외뿔소자리 산개성단','Monoceros Cluster'],
['M51','소용돌이 은하','Whirlpool Galaxy'],
['M52','카시오페이아 산개성단','Cassiopeia Cluster'],
['M53','머리털자리 구상성단','Coma Berenices Cluster'],
['M54','궁수자리 구상성단','Sagittarius Cluster'],
['M55','궁수자리 구상성단','Sagittarius Cluster'],
['M56','거문고자리 구상성단','Lyra Cluster'],
['M57','고리 성운','Ring Nebula'],
['M58','처녀자리 막대나선은하','Virgo Galaxy'],
['M59','처녀자리 타원은하','Virgo Galaxy'],
['M60','처녀자리 타원은하','Virgo Galaxy'],
['M61','처녀자리 나선은하','Virgo Galaxy'],
['M62','뱀주인자리 구상성단','Ophiuchus Cluster'],
['M63','해바라기 은하','Sunflower Galaxy'],
['M64','검은 눈 은하','Black Eye Galaxy'],
['M65','사자자리 나선은하','Leo Galaxy'],
['M66','사자자리 나선은하','Leo Galaxy'],
['M67','게자리 산개성단','Cancer Cluster'],
['M68','바다뱀자리 구상성단','Hydra Globular Cluster'],
['M69','궁수자리 구상성단','Sagittarius Cluster'],
['M70','궁수자리 구상성단','Sagittarius Cluster'],
['M71','화살자리 구상성단','Sagitta Cluster'],
['M72','물병자리 구상성단','Aquarius Cluster'],
['M73','물병자리 별무리','Aquarius Asterism'],
['M74','물고기자리 은하','Phantom Galaxy'],
['M75','궁수자리 구상성단','Sagittarius Cluster'],
['M76','작은 아령 성운','Little Dumbbell Nebula'],
['M77','고래자리 은하','Seyfert Galaxy'],
['M78','반사 성운','Reflection Nebula'],
['M79','토끼자리 구상성단','Lepus Cluster'],
['M80','전갈자리 구상성단','Scorpius Cluster'],
['M81','보데 은하','Bode Galaxy'],
['M82','시가 은하','Cigar Galaxy'],
['M83','남쪽 바람개비 은하','Southern Pinwheel Galaxy'],
['M84','처녀자리 렌즈형 은하','Virgo Galaxy'],
['M85','머리털자리 렌즈형 은하','Coma Berenices Galaxy'],
['M86','처녀자리 렌즈형 은하','Virgo Galaxy'],
['M87','처녀자리 타원은하','Virgo A'],
['M88','머리털자리 나선은하','Coma Berenices Galaxy'],
['M89','처녀자리 타원은하','Virgo Galaxy'],
['M90','처녀자리 나선은하','Virgo Galaxy'],
['M91','머리털자리 막대나선은하','Coma Berenices Galaxy'],
['M92','헤라클레스 구상성단','Hercules Cluster'],
['M93','고물자리 산개성단','Puppis Cluster'],
['M94','악마의 눈 은하','Cat’s Eye Galaxy'],
['M95','사자자리 막대나선은하','Leo Galaxy'],
['M96','사자자리 나선은하','Leo Galaxy'],
['M97','부엉이 성운','Owl Nebula'],
['M98','머리털자리 나선은하','Coma Berenices Galaxy'],
['M99','머리털자리 나선은하','Coma Berenices Galaxy'],
['M100','머리털자리 나선은하','Coma Berenices Galaxy'],
['M101','바람개비 은하','Pinwheel Galaxy'],
['M102','방추 은하','Spindle Galaxy'],
['M103','카시오페이아 산개성단','Cassiopeia Cluster'],
['M104','솜브레로 은하','Sombrero Galaxy'],
['M105','사자자리 타원은하','Leo Galaxy'],
['M106','사냥개자리 나선은하','Canes Venatici Galaxy'],
['M107','뱀주인자리 구상성단','Ophiuchus Cluster'],
['M108','큰곰자리 나선은하','Ursa Major Galaxy'],
['M109','큰곰자리 막대나선은하','Ursa Major Galaxy'],
['M110','안드로메다 왜소타원의하','Andromeda Satellite Galaxy']
];
const STORAGE_KEY='lucidas_messier_v2';
let messierState={};
try{
messierState=JSON.parse(localStorage.getItem(STORAGE_KEY)||'{}')||{};
}catch{
messierState={};
}
const grid=document.getElementById('messier-grid');
const countEl=document.getElementById('messier-count');
const progressEl=document.getElementById('messier-progress');
const badge=document.getElementById('master-badge');
const searchEl=document.getElementById('messier-search');
const filterEl=document.getElementById('messier-filter');
const fileInput=document.getElementById('messier-file-input');
let uploadTarget=null;
function saveMessier(){
try{
localStorage.setItem(STORAGE_KEY,JSON.stringify(messierState));
}catch{
alert('저장 공간이 부족합니다. 사진 크기를 줄여 다시 시도해주세요.');
}
}
function compressImage(file,maxWidth=1200,quality=.78){
return new Promise((resolve,reject)=>{
const reader=new FileReader();
reader.onload=e=>{
const img=new Image();
img.onload=()=>{
let width=img.width;
let height=img.height;
if(width>maxWidth){
height=Math.round(height*maxWidth/width);
width=maxWidth;
}
const canvas=document.createElement('canvas');
canvas.width=width;
canvas.height=height;
const ctx=canvas.getContext('2d');
ctx.drawImage(img,0,0,width,height);
resolve(canvas.toDataURL('image/jpeg',quality));
};
img.onerror=reject;
img.src=e.target.result;
};
reader.onerror=reject;
reader.readAsDataURL(file);
});
}
function renderMessier(){
const q=searchEl.value.trim().toLowerCase();
const filter=filterEl.value;
grid.innerHTML='';
const doneCount=MESSIER_NAMES.filter(m=>messierState[m[0]] && messierState[m[0]].image).length;
countEl.textContent=doneCount+' / 110';
progressEl.style.width=(doneCount/110*100)+'%';
badge.classList.toggle('hidden',doneCount!==110);
MESSIER_NAMES.forEach(m=>{
const state=messierState[m[0]]||{};
const done=!!state.image;
if(filter==='done' && !done)return;
if(filter==='todo' && done)return;
if(q && !m.join(' ').toLowerCase().includes(q))return;
const card=document.createElement('article');
card.className='messier-card '+(done?'done ':'')+'bg-white/5 border border-white/10 rounded-2xl overflow-hidden';
const photoArea=done?'<div class="relative"><img class="messier-photo w-full" src="'+state.image+'" alt="'+m[0]+' 관측 사진"><div class="absolute top-3 right-3 stamp px-3 py-1 rounded border border-amber-300 text-amber-300 bg-gray-950/90 text-xs font-bold">관측 완료</div></div>':'<div class="messier-photo w-full flex items-center justify-center bg-gradient-to-br from-gray-900 to-black text-gray-600 text-5xl font-bold">'+m[0]+'</div>';
card.innerHTML=photoArea+'<div class="p-5"><div class="flex justify-between items-start gap-3"><div><p class="text-amber-300 font-bold text-lg">'+m[0]+'</p><h4 class="font-semibold text-lg">'+m[1]+'</h4><p class="text-xs text-gray-500 mt-1">'+m[2]+'</p></div><span class="text-2xl">'+(done?'🔭':'○')+'</span></div><div class="mt-5 flex gap-2">'+(done?'<button type="button" class="replace-btn flex-1 px-3 py-2 rounded-lg bg-white/10 hover:bg-white/20 text-sm">사진 변경</button><button type="button" class="remove-btn px-3 py-2 rounded-lg bg-red-500/10 border border-red-400/20 text-red-300 text-sm">삭제</button>':'<button type="button" class="upload-btn w-full px-3 py-2 rounded-lg bg-amber-500 text-gray-900 font-semibold text-sm">📷 관측 사진 등록</button>')+'</div></div>';
if(done){
card.querySelector('.replace-btn').onclick=()=>openUpload(m[0]);
card.querySelector('.remove-btn').onclick=()=>{
if(confirm(m[0]+' 관측 기록을 삭제할까요?')){
delete messierState[m[0]];
saveMessier();
renderMessier();
}
};
}else{
card.querySelector('.upload-btn').onclick=()=>openUpload(m[0]);
}
grid.appendChild(card);
});
}
function openUpload(id){
uploadTarget=id;
fileInput.value='';
fileInput.click();
}
fileInput.addEventListener('change',async e=>{
const file=e.target.files[0];
if(!file || !uploadTarget)return;
if(!file.type.startsWith('image/')){
alert('이미지 파일만 등록할 수 있습니다.');
return;
}
try{
const compressed=await compressImage(file,1200,.78);
messierState[uploadTarget]={image:compressed,updatedAt:new Date().toISOString()};
saveMessier();
renderMessier();
uploadTarget=null;
}catch{
alert('사진을 처리하지 못했습니다.');
}
});
searchEl.addEventListener('input',renderMessier);
filterEl.addEventListener('change',renderMessier);
document.getElementById('messier-reset').onclick=()=>{
if(confirm('모든 메시에 관측 기록을 삭제할까요?')){
messierState={};
saveMessier();
renderMessier();
}
};
renderMessier();
const skyBtn=document.getElementById('sky-btn');
const skyPanel=document.getElementById('sky-panel');
const closeSkyBtn=document.getElementById('close-sky-btn');
skyBtn.addEventListener('click',async function(e){
e.preventDefault();
e.stopPropagation();
skyPanel.classList.toggle('hidden');
if(skyPanel.classList.contains('hidden'))return;
document.getElementById('cloud-percent').textContent='불러오는 중...';
document.getElementById('cloud-bar').style.width='0%';
document.getElementById('index-display').textContent='⏳ 확인 중';
document.getElementById('index-description').textContent='현재 관측 조건을 확인하고 있습니다.';
try{
const response=await fetch('https://api.open-meteo.com/v1/forecast?latitude=35.10&longitude=129.03&current=cloud_cover&timezone=Asia%2FSeoul');
if(!response.ok)throw new Error('Weather API Error');
const data=await response.json();
const cloudCover=data.current?.cloud_cover;
if(cloudCover==null)throw new Error('Cloud data unavailable');
document.getElementById('cloud-percent').textContent=cloudCover+'%';
document.getElementById('cloud-bar').style.width=cloudCover+'%';
let result;
if(cloudCover<=20){
result=['⭐⭐⭐⭐⭐','매우 좋음','구름이 거의 없어 천체 관측에 최적의 조건입니다.'];
}else if(cloudCover<=40){
result=['⭐⭐⭐⭐','좋음','대부분의 천체를 관측하기 좋은 조건입니다.'];
}else if(cloudCover<=60){
result=['⭐⭐⭐','보통','밝은 별과 행성 등 밝은 천체 위주로 관측하는 것이 좋습니다.'];
}else if(cloudCover<=80){
result=['⭐⭐','흐림','구름 때문에 천체 관측이 다소 어려울 수 있습니다.'];
}else{
result=['⭐','매우 흐림','구름이 많아 천체 관측이 어려운 조건입니다.'];
}
document.getElementById('index-display').textContent=result[0]+' '+result[1];
document.getElementById('index-description').textContent=result[2];
}catch(error){
console.error(error);
document.getElementById('cloud-percent').textContent='확인 불가';
document.getElementById('cloud-bar').style.width='0%';
document.getElementById('index-display').textContent='⚠️ 오류';
document.getElementById('index-description').textContent='날씨 데이터를 불러오지 못했습니다. 잠시 후 다시 시도해주세요.';
}
});
closeSkyBtn.addEventListener('click',function(e){
e.preventDefault();
e.stopPropagation();
skyPanel.classList.add('hidden');
});
document.addEventListener('click',function(e){
if(!skyPanel.classList.contains('hidden') && !skyPanel.contains(e.target) && e.target!==skyBtn){
skyPanel.classList.add('hidden');
}
});
const mobileMenuBtn=document.getElementById('mobile-menu-btn');
const mobileMenu=document.getElementById('mobile-menu');
mobileMenuBtn.onclick=function(e){
e.preventDefault();
e.stopPropagation();
mobileMenu.classList.toggle('hidden');
};
document.querySelectorAll('.mobile-link').forEach(link=>{
link.onclick=()=>{
mobileMenu.classList.add('hidden');
};
});
let posts=[];
try{
posts=JSON.parse(localStorage.getItem('lucidas_posts')||'[]')||[];
}catch{
posts=[];
}
let postImage=null;
const postForm=document.getElementById('post-form');
const imageInput=document.getElementById('image-input');
document.getElementById('upload-btn').onclick=()=>imageInput.click();
imageInput.onchange=async e=>{
const f=e.target.files[0];
if(!f)return;
if(!f.type.startsWith('image/')){
alert('이미지 파일만 선택할 수 있습니다.');
return;
}
try{
postImage=await compressImage(f,1000,.75);
document.getElementById('image-name').textContent=f.name;
document.getElementById('preview-img').src=postImage;
document.getElementById('image-preview').classList.remove('hidden');
}catch{
alert('사진을 처리하지 못했습니다.');
}
};
function renderPosts(){
const list=document.getElementById('messages-list');
const empty=document.getElementById('empty-board');
list.innerHTML='';
empty.classList.toggle('hidden',posts.length>0);
posts.forEach(p=>{
const el=document.createElement('article');
el.className='bg-white/5 border border-white/10 rounded-xl p-4';
el.innerHTML='<div class="flex justify-between mb-2"><b class="text-amber-300"></b><span class="text-xs text-gray-500"></span></div><p class="whitespace-pre-wrap text-gray-200"></p>'+(p.image?'<img class="mt-3 max-h-60 rounded-lg object-cover">':'')+'<button type="button" class="delete-post mt-3 text-xs text-red-300">삭제</button>';
el.querySelector('b').textContent=p.nickname;
el.querySelector('span').textContent=new Date(p.time).toLocaleString('ko-KR');
el.querySelector('p').textContent=p.message;
if(p.image){
el.querySelector('img').src=p.image;
}
el.querySelector('.delete-post').onclick=()=>{
posts=posts.filter(x=>x!==p);
try{
localStorage.setItem('lucidas_posts',JSON.stringify(posts));
}catch{}
renderPosts();
};
list.appendChild(el);
});
}
postForm.onsubmit=e=>{
e.preventDefault();
const n=document.getElementById('nickname-input').value.trim()||'익명';
const m=document.getElementById('message-input').value.trim();
if(!m)return;
posts.unshift({
nickname:n,
message:m,
image:postImage,
time:new Date().toISOString()
});
try{
localStorage.setItem('lucidas_posts',JSON.stringify(posts));
}catch{
posts.shift();
alert('게시물을 저장할 공간이 부족합니다.');
return;
}
postForm.reset();
postImage=null;
document.getElementById('image-preview').classList.add('hidden');
document.getElementById('image-name').textContent='';
renderPosts();
};
renderPosts();
let currentMonth=new Date(2026,new Date().getMonth(),1);
const events={
'2026-01-03':[{title:'보름달',desc:'달이 가장 밝게 보이는 시기입니다.'}],
'2026-01-04':[{title:'사분의자리 유성우 극대',desc:'1월 대표 유성우인 사분의자리 유성우를 관측해보세요.'}],
'2026-01-10':[{title:'하현달',desc:'달의 절반이 밝게 보입니다.'}],
'2026-01-18':[{title:'신월',desc:'달빛이 거의 없어 어두운 천체 관측에 유리합니다.'}],
'2026-01-26':[{title:'상현달',desc:'달의 절반이 밝게 보입니다.'}],
'2026-02-01':[{title:'보름달',desc:'보름달을 관측해보세요.'}],
'2026-02-09':[{title:'하현달',desc:'달의 절반이 밝게 보입니다.'}],
'2026-02-17':[{title:'신월',desc:'달빛이 적어 성운과 은하 관측에 유리합니다.'}],
'2026-02-24':[{title:'상현달',desc:'달의 절반이 밝게 보입니다.'}],
'2026-03-03':[{title:'보름달',desc:'보름달을 관측해보세요.'}],
'2026-03-11':[{title:'하현달',desc:'달의 절반이 밝게 보입니다.'}],
'2026-03-19':[{title:'신월',desc:'어두운 밤하늘을 관측하기 좋은 시기입니다.'}],
'2026-03-26':[{title:'상현달',desc:'달의 절반이 밝게 보입니다.'}],
'2026-04-02':[{title:'보름달',desc:'보름달이 뜹니다.'}],
'2026-04-10':[{title:'하현달',desc:'달의 절반이 밝게 보입니다.'}],
'2026-04-17':[{title:'신월',desc:'달빛이 적어 어두운 천체 관측에 유리합니다.'}],
'2026-04-22':[{title:'거문고자리 유성우 극대 시기',desc:'봄철 대표 유성우인 거문고자리 유성우를 관측해보세요.'}],
'2026-04-24':[{title:'상현달',desc:'달의 절반이 밝게 보입니다.'}],
'2026-05-01':[{title:'보름달',desc:'보름달을 관측해보세요.'}],
'2026-05-05':[{title:'물병자리 에타 유성우 극대 시기',desc:'새벽 시간대 유성우 관측을 시도해보세요.'}],
'2026-05-09':[{title:'하현달',desc:'달의 절반이 밝게 보입니다.'}],
'2026-05-17':[{title:'신월',desc:'달빛이 적어 은하와 성운 관측에 유리합니다.'}],
'2026-05-23':[{title:'상현달',desc:'달의 절반이 밝게 보입니다.'}],
'2026-05-31':[{title:'보름달',desc:'한 달에 두 번째 보름달입니다.'}],
'2026-06-08':[{title:'하현달',desc:'달의 절반이 밝게 보입니다.'}],
'2026-06-15':[{title:'신월',desc:'어두운 밤하늘을 관측하기 좋은 시기입니다.'}],
'2026-06-22':[{title:'상현달',desc:'달의 절반이 밝게 보입니다.'}],
'2026-06-30':[{title:'보름달',desc:'보름달을 관측해보세요.'}],
'2026-07-07':[{title:'하현달',desc:'달의 절반이 밝게 보입니다.'}],
'2026-07-14':[{title:'신월',desc:'달빛이 적어 별과 심천체 관측에 유리합니다.'}],
'2026-07-21':[{title:'상현달',desc:'달의 절반이 밝게 보입니다.'}],
'2026-07-28':[{title:'남쪽 델타 물병자리 유성우 활동 시기',desc:'7월 말부터 남쪽 델타 물병자리 유성우를 관측하기 좋습니다.'}],
'2026-07-29':[{title:'보름달',desc:'보름달을 관측해보세요.'}],
'2026-08-05':[{title:'하현달',desc:'달의 절반이 밝게 보입니다.'}],
'2026-08-12':[{title:'페르세우스자리 유성우 극대',desc:'여름철 대표 유성우입니다. 밤하늘에서 밝은 유성을 찾아보세요.'},{title:'신월',desc:'달빛이 적어 유성우 관측에도 유리한 시기입니다.'}],
'2026-08-19':[{title:'상현달',desc:'달의 절반이 밝게 보입니다.'}],
'2026-08-28':[{title:'보름달',desc:'보름달을 관측해보세요.'}],
'2026-09-04':[{title:'하현달',desc:'달의 절반이 밝게 보입니다.'}],
'2026-09-11':[{title:'신월',desc:'어두운 밤하늘을 관측하기 좋은 시기입니다.'}],
'2026-09-18':[{title:'상현달',desc:'달의 절반이 밝게 보입니다.'}],
'2026-09-26':[{title:'보름달',desc:'보름달을 관측해보세요.'}],
'2026-10-03':[{title:'하현달',desc:'달의 절반이 밝게 보입니다.'}],
'2026-10-10':[{title:'신월',desc:'어두운 밤하늘에서 성운과 은하를 관측하기 좋습니다.'}],
'2026-10-18':[{title:'상현달',desc:'달의 절반이 밝게 보입니다.'}],
'2026-10-21':[{title:'오리온자리 유성우 극대 시기',desc:'가을철 대표 유성우 중 하나입니다.'}],
'2026-10-26':[{title:'보름달',desc:'보름달을 관측해보세요.'}],
'2026-11-01':[{title:'하현달',desc:'달의 절반이 밝게 보입니다.'}],
'2026-11-09':[{title:'신월',desc:'어두운 밤하늘을 관측하기 좋은 시기입니다.'}],
'2026-11-17':[{title:'상현달',desc:'달의 절반이 밝게 보입니다.'},{title:'사자자리 유성우 극대 시기',desc:'사자자리 방향에서 유성을 찾아보세요.'}],
'2026-11-24':[{title:'보름달',desc:'보름달을 관측해보세요.'}],
'2026-12-01':[{title:'하현달',desc:'달의 절반이 밝게 보입니다.'}],
'2026-12-09':[{title:'신월',desc:'어두운 밤하늘을 관측하기 좋은 시기입니다.'}],
'2026-12-13':[{title:'쌍둥이자리 유성우 극대 시기',desc:'겨울철 대표 유성우입니다. 쌍둥이자리 방향을 관측해보세요.'}],
'2026-12-17':[{title:'상현달',desc:'달의 절반이 밝게 보입니다.'}],
'2026-12-24':[{title:'보름달',desc:'연말 보름달을 관측해보세요.'}],
'2026-12-30':[{title:'하현달',desc:'달의 절반이 밝게 보입니다.'}]
};
function formatDate(y,m,d){
return y+'-'+String(m+1).padStart(2,'0')+'-'+String(d).padStart(2,'0');
}
function renderCalendar(){
const y=currentMonth.getFullYear();
const m=currentMonth.getMonth();
const days=new Date(y,m+1,0).getDate();
const first=new Date(y,m,1).getDay();
const names=['1월','2월','3월','4월','5월','6월','7월','8월','9월','10월','11월','12월'];
document.getElementById('calendar-month-display').textContent=y+'년 '+names[m];
const box=document.getElementById('calendar-days');
box.innerHTML='';
['일','월','화','수','목','금','토'].forEach((x,i)=>{
const d=document.createElement('div');
d.className='text-center text-xs py-2 '+(i===0?'text-red-400':i===6?'text-blue-400':'text-gray-500');
d.textContent=x;
box.appendChild(d);
});
for(let i=0;i<first;i++){
box.appendChild(document.createElement('div'));
}
const today=new Date();
for(let day=1;day<=days;day++){
const d=document.createElement('button');
d.type='button';
const date=formatDate(y,m,day);
const dayEvents=events[date]||[];
d.className='p-3 rounded-lg bg-white/5 hover:bg-amber-400/20 text-sm min-h-[55px] transition';
if(dayEvents.length){
d.classList.add('calendar-event-day');
}
if(today.getFullYear()===y&&today.getMonth()===m&&today.getDate()===day){
d.classList.add('today-day');
}
d.innerHTML='<b>'+day+'</b>';
if(dayEvents.length){
d.innerHTML+='<div class="text-amber-300 text-xs mt-1">★ '+dayEvents.length+'</div>';
}
d.onclick=()=>renderEvents(date);
box.appendChild(d);
}
renderEvents();
}
function renderEvents(date){
const list=document.getElementById('calendar-events-list');
list.innerHTML='';
let filtered=[];
if(date){
filtered=(events[date]||[]).map(e=>({date:date,title:e.title,desc:e.desc}));
}else{
const prefix=currentMonth.getFullYear()+'-'+String(currentMonth.getMonth()+1).padStart(2,'0')+'-';
Object.keys(events).sort().forEach(key=>{
if(key.startsWith(prefix)){
events[key].forEach(e=>{
filtered.push({date:key,title:e.title,desc:e.desc});
});
}
});
}
if(!filtered.length){
list.innerHTML='<div class="text-center py-6"><p class="text-gray-500">등록된 천문 현상이 없습니다.</p></div>';
return;
}
filtered.forEach(e=>{
const d=document.createElement('div');
d.className='border-b border-white/10 pb-4';
d.innerHTML='<h5 class="font-semibold text-amber-300"></h5><p class="text-sm text-gray-400 mt-1"></p><p class="text-sm mt-2"></p>';
d.children[0].textContent=e.title;
d.children[1].textContent=e.date;
d.children[2].textContent=e.desc;
list.appendChild(d);
});
}
const modal=document.getElementById('calendar-modal');
document.getElementById('calendar-btn').onclick=()=>{
modal.classList.remove('hidden');
modal.classList.add('flex');
renderCalendar();
};
document.getElementById('close-calendar-btn').onclick=()=>{
modal.classList.add('hidden');
modal.classList.remove('flex');
};
modal.onclick=e=>{
if(e.target===modal){
modal.classList.add('hidden');
modal.classList.remove('flex');
}
};
document.getElementById('prev-month-btn').onclick=()=>{
currentMonth=new Date(currentMonth.getFullYear(),currentMonth.getMonth()-1,1);
renderCalendar();
};
document.getElementById('next-month-btn').onclick=()=>{
currentMonth=new Date(currentMonth.getFullYear(),currentMonth.getMonth()+1,1);
renderCalendar();
};
</script>
</body>
