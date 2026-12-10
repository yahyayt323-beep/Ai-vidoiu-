
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#090b16">
<title>AI Video Studio</title>
<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>

<style>
:root {
  --bg:#090b16;
  --panel:#121629;
  --line:#29314d;
  --text:#f6f7ff;
  --muted:#9ca7c7;
  --purple:#8267ff;
  --cyan:#4dd8e8;
}
*{box-sizing:border-box}
body{
  margin:0;background:var(--bg);color:var(--text);
  font-family:Arial,sans-serif;
}
button,input,textarea,select{font:inherit}
button{
  cursor:pointer;border:0;border-radius:12px;
  padding:12px 17px;color:white;
  background:linear-gradient(120deg,#8267ff,#5c7cff);
  font-weight:bold;
}
button:disabled{opacity:.5}
input,textarea,select{
  width:100%;padding:13px;margin-top:7px;
  border:1px solid var(--line);border-radius:11px;
  background:#0d1121;color:white;
}
textarea{min-height:120px}
label{display:block;color:var(--muted);margin-top:15px}
.wrap{max-width:1150px;margin:auto;padding:18px}
header{
  display:flex;justify-content:space-between;
  align-items:center;padding:15px 0 25px;
}
.logo{font-size:24px;font-weight:bold}
.logo span{color:var(--cyan)}
.panel,.card,.sidebar{
  background:var(--panel);
  border:1px solid var(--line);
  border-radius:18px;padding:18px;
}
.hidden{display:none!important}
.muted{color:var(--muted)}
.auth{max-width:450px;margin:50px auto}
.layout{display:grid;grid-template-columns:220px 1fr;gap:18px}
.sidebar{height:max-content}
.nav{display:grid;gap:9px}
.nav button{
  background:transparent;border:1px solid var(--line);
  text-align:right;
}
.nav button.active{background:#252044}
.hero{
  padding:25px;margin-bottom:18px;border-radius:20px;
  background:linear-gradient(120deg,#29204e,#152b42);
}
h1{font-size:30px}
h2{font-size:21px}
.row{display:grid;grid-template-columns:1fr 1fr;gap:12px}
.grid{display:grid;grid-template-columns:repeat(3,1fr);gap:13px}
.metric{font-size:27px;font-weight:bold;margin:10px 0}
.price{font-size:28px;font-weight:bold;color:var(--cyan)}
.actions{display:flex;gap:10px;flex-wrap:wrap;margin-top:18px}
.outline{background:transparent;border:1px solid var(--line)}
.notice{
  padding:13px;background:#19213b;
  border-radius:12px;margin-top:12px;
}
.error{background:#492035}
.ok{background:#123b30}
.video-list{display:grid;grid-template-columns:1fr 1fr;gap:12px}
.video{padding:12px;background:#0d1121;border-radius:12px}
.video video{width:100%;border-radius:10px}
.small{font-size:12px}
@media(max-width:750px){
  .layout{grid-template-columns:1fr}
  .grid{grid-template-columns:1fr}
  .row{grid-template-columns:1fr}
  .video-list{grid-template-columns:1fr}
  .nav{grid-template-columns:repeat(3,1fr)}
  .nav button{text-align:center;font-size:12px}
}
</style>
</head>

<body>
<div class="wrap">

<header>
  <div class="logo">✦ AI <span>VIDEO STUDIO</span></div>
  <div id="userBar" class="hidden">
    <span id="userEmail"></span>
    <button id="logoutBtn">خروج</button>
  </div>
</header>

<!-- تسجيل الدخول -->
<section id="authView" class="panel auth">
  <h1>مرحبا بك 👋</h1>
  <p class="muted">أنشئ حسابك وابدأ صناعة الفيديوهات.</p>

  <div id="authNotice" class="notice hidden"></div>

  <label>البريد الإلكتروني</label>
  <input id="email" type="email" placeholder="Email">

  <label>كلمة المرور</label>
  <input id="password" type="password" placeholder="Password">

  <div class="actions">
    <button id="signupBtn">إنشاء حساب</button>
    <button id="loginBtn" class="outline">دخول</button>
  </div>
</section>

<!-- التطبيق -->
<section id="appView" class="hidden">

  <div class="hero">
    <h1>حوّل أفكارك إلى فيديوهات 🎬</h1>
    <p>أنشئ فيديوهات الذكاء الاصطناعي بسهولة.</p>
  </div>

  <div class="layout">

    <aside class="sidebar">
      <div class="nav">
        <button class="active" data-page="studio">استوديو التوليد</button>
        <button data-page="library">مكتبتي</button>
        <button data-page="plans">الاشتراكات</button>
      </div>

      <hr style="border-color:#29314d;margin:20px 0">

      <p class="muted">رصيدك الحالي</p>
      <div class="metric" id="credits">5</div>
      <p id="planStatus" class="muted">الباقة: Free</p>
    </aside>

    <main>

      <!-- استوديو التوليد -->
      <section id="page-studio" class="panel">
        <h2>إنشاء فيديو جديد</h2>

        <label>وصف الفيديو</label>
        <textarea id="prompt"
          placeholder="اكتب وصف الفيديو الذي تريد إنشاءه..."></textarea>

        <div class="row">
          <div>
            <label>طريقة التوليد</label>
            <select id="mode">
              <option value="text">من النص إلى فيديو</option>
              <option value="image">من الصورة إلى فيديو</option>
            </select>
          </div>

          <div>
            <label>الستايل</label>
            <select id="style">
              <option value="cinematic">سينمائي</option>
              <option value="realistic">واقعي</option>
              <option value="anime">أنمي</option>
              <option value="cartoon">كرتوني 3D</option>
              <option value="commercial">إعلاني</option>
            </select>
          </div>

          <div>
            <label>أبعاد الفيديو</label>
            <select id="ratio">
              <option value="9:16">TikTok 9:16</option>
              <option value="16:9">YouTube 16:9</option>
              <option value="1:1">مربع 1:1</option>
            </select>
          </div>

          <div>
            <label>رفع صورة</label>
            <input id="imageFile" type="file"
              accept="image/png,image/jpeg,image/webp">
          </div>
        </div>

        <div class="actions">
          <button id="generateBtn">✦ إنشاء الفيديو</button>
          <button id="clearBtn" class="outline">مسح</button>
        </div>

        <div id="genNotice" class="notice hidden"></div>
        <p class="muted small">توليد الفيديو يحتاج إعداد محرك AI وربطه بالخادم.</p>
      </section>

      <!-- مكتبة الفيديوهات -->
      <section id="page-library" class="panel hidden">
        <h2>مكتبتي 🎞️</h2>
        <div id="videoList" class="video-list">
          <p class="muted">لا توجد فيديوهات بعد.</p>
        </div>
      </section>

      <!-- الاشتراكات -->
      <section id="page-plans" class="panel hidden">
        <h2>اختر الاشتراك المناسب</h2>

        <div class="grid">

          <div class="card">
            <h3>FREE</h3>
            <div class="price">0$</div>
            <p>رصيد تجريبي محدود</p>
            <p>تجربة التطبيق</p>
            <button disabled>الباقة المجانية</button>
          </div>

          <div class="card">
            <h3>PRO ⭐</h3>
            <div class="price">9.99$</div>
            <p>رصيد شهري أكبر</p>
            <p>جودة HD حسب المحرك</p>
            <p>بدون علامة مائية إذا دعمها المحرك</p>
            <button class="subscribeBtn" data-plan="pro">
              اختيار PRO
            </button>
          </div>

          <div class="card">
            <h3>PREMIUM 👑</h3>
            <div class="price">19.99$</div>
            <p>رصيد أكبر</p>
            <p>أولوية التوليد</p>
            <p>خيارات موسعة</p>
            <button class="subscribeBtn" data-plan="premium">
              اختيار PREMIUM
            </button>
          </div>

        </div>

        <div id="billingNotice" class="notice">
          الدفع غير مفعّل حالياً. يجب إعداد مزود دفع مؤهل وWebhook آمن.
        </div>
      </section>

    </main>
  </div>
</section>

</div>

<script>
(() => {

  // إعداد Supabase
  const SUPABASE_URL =
    "https://tmarzbmxteddwzliluba.supabase.co";

  const SUPABASE_ANON_KEY =
    "ضع_هنا_مفتاح_SUPABASE_PUBLISHABLE_أو_ANON";

  const client = window.supabase.createClient(
    SUPABASE_URL,
    SUPABASE_ANON_KEY
  );

  const $ = id => document.getElementById(id);

  let currentUser = null;

  function message(element,text,type=""){
    element.textContent=text;
    element.className="notice "+type;
    element.classList.remove("hidden");
  }

  function show(element,visible){
    element.classList.toggle("hidden",!visible);
  }

  async function render(user){
    currentUser=user;

    show($("authView"),!user);
    show($("appView"),!!user);
    show($("userBar"),!!user);

    if(!user)return;

    $("userEmail").textContent=user.email || "";

    await loadProfile();
    await loadVideos();
  }

  // متابعة تسجيل الدخول
  client.auth.onAuthStateChange((event,session)=>{
    render(session?.user || null);
  });

  client.auth.getSession().then(({data})=>{
    render(data.session?.user || null);
  });

  // إنشاء الحساب والدخول
  async function authenticate(action){

    const email=$("email").value.trim();
    const password=$("password").value;

    if(!email || password.length<6){
      message($("authNotice"),
        "أدخل البريد وكلمة مرور من 6 أحرف على الأقل.",
        "error");
      return;
    }

    let result;

    if(action==="signup"){
      result=await client.auth.signUp({email,password});
    }else{
      result=await client.auth.signInWithPassword({
        email,password
      });
    }

    if(result.error){
      message($("authNotice"),result.error.message,"error");
    }else if(action==="signup"){
      message($("authNotice"),
        "تم إرسال طلب التسجيل. تحقق من بريدك الإلكتروني إذا طُلب منك ذلك.",
        "ok");
    }
  }

  $("signupBtn").onclick=()=>authenticate("signup");
  $("loginBtn").onclick=()=>authenticate("login");

  $("logoutBtn").onclick=async()=>{
    await client.auth.signOut();
  };

  // معلومات المستخدم
  async function loadProfile(){

    const {data,error}=await client
      .from("profiles")
      .select("credits,plan")
      .eq("id",currentUser.id)
      .maybeSingle();

    if(error){
      $("credits").textContent="—";
      return;
    }

    $("credits").textContent=data?.credits ?? 5;
    $("planStatus").textContent=
      "الباقة: "+(data?.plan || "Free");
  }

  // التنقل بين الصفحات
  document.querySelectorAll("[data-page]").forEach(button=>{

    button.onclick=()=>{

      document.querySelectorAll("[data-page]")
        .forEach(b=>b.classList.toggle("active",b===button));

      ["studio","library","plans"].forEach(page=>{
        show($("page-"+page),page===button.dataset.page);
      });

      if(button.dataset.page==="library"){
        loadVideos();
      }
    };
  });

  $("clearBtn").onclick=()=>{
    $("prompt").value="";
    $("imageFile").value="";
  };

  // تحميل الفيديوهات
  async function loadVideos(){

    if(!currentUser)return;

    const {data,error}=await client
      .from("videos")
      .select("id,prompt,status,video_url,created_at")
      .eq("user_id",currentUser.id)
      .order("created_at",{ascending:false})
      .limit(30);

    const root=$("videoList");
    root.innerHTML="";

    if(error || !data?.length){
      root.innerHTML="<p>لا توجد فيديوهات بعد.</p>";
      return;
    }

    data.forEach(item=>{

      const card=document.createElement("article");
      card.className="video";

      const title=document.createElement("p");
      title.textContent=item.prompt || "فيديو جديد";
      card.appendChild(title);

      const status=document.createElement("p");
      status.className="muted small";
      status.textContent="الحالة: "+item.status;
      card.appendChild(status);

      if(item.video_url){

        const video=document.createElement("video");
        video.controls=true;
        video.src=item.video_url;
        card.appendChild(video);

        const link=document.createElement("a");
        link.href=item.video_url;
        link.download="video.mp4";
        link.textContent="تحميل الفيديو";
        link.style.color="#4dd8e8";
        card.appendChild(link);
      }

      root.appendChild(card);
    });
  }

  // رفع الصورة وإرسال طلب التوليد
  $("generateBtn").onclick=async()=>{

    const prompt=$("prompt").value.trim();
    const mode=$("mode").value;
    const file=$("imageFile").files[0];

    if(!prompt || prompt.length<5){
      message($("genNotice"),"اكتب وصفاً للفيديو.","error");
      return;
    }

    if(mode==="image" && !file){
      message($("genNotice"),"ارفع صورة أولاً.","error");
      return;
    }

    $("generateBtn").disabled=true;
    message($("genNotice"),"جاري تجهيز الطلب...");

    try{

      let image_url=null;

      if(file){

        if(file.size>5*1024*1024){
          throw new Error("حجم الصورة يجب ألا يتجاوز 5MB.");
        }

        const path=currentUser.id+"/"+Date.now()+"-"+file.name;

        const upload=await client.storage
          .from("video-inputs")
          .upload(path,file);

        if(upload.error)throw upload.error;

        const signed=await client.storage
          .from("video-inputs")
          .createSignedUrl(path,3600);

        if(signed.error)throw signed.error;

        image_url=signed.data.signedUrl;
      }

      const {data,error}=await client.functions.invoke(
        "generate-video",
        {
          body:{
            prompt,
            mode,
            style:$("style").value,
            aspect_ratio:$("ratio").value,
            image_url
          }
        }
      );

      if(error)throw error;

      message($("genNotice"),
        "تم إرسال طلب التوليد بنجاح. رقم المهمة: "+
        (data?.prediction_id || data?.id || "تم الاستلام"),
        "ok");

      await loadProfile();
      await loadVideos();

    }catch(error){

      message($("genNotice"),
        error.message || "حدث خطأ أثناء التوليد.",
        "error");

    }finally{

      $("generateBtn").disabled=false;
    }
  };

  // الاشتراكات: غير مفعّلة حتى إعداد الدفع الآمن
  document.querySelectorAll(".subscribeBtn").forEach(button=>{

    button.onclick=()=>{
      message($("billingNotice"),
        "الدفع غير مفعّل بعد. يلزم إعداد Checkout وWebhook والتحقق من الحساب التجاري.",
        "error");
    };

  });

})();
</script>
</body>
</html>

