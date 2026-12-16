# 📈 한·미 주식 계산기 (웹도구 1호)

**배포 주소: <https://yunhaer.github.io/stock-calc/>** (GitHub Pages, `main` 브랜치 루트)

물타기·불타기 평균단가, 목표 수익률·본전가, 미국주식 양도소득세(22%)를 한 화면에서 계산하는 **순수 정적 웹사이트**입니다.
서버·빌드·데이터베이스가 필요 없어서 파일을 그대로 올리면 바로 서비스됩니다.

```
web-tools/stock-calc/
├── index.html      ← 계산기 본체 (HTML + CSS + JS 한 파일, 외부 라이브러리 0개)
├── privacy.html    ← 개인정보처리방침 (애드센스 승인에 필요)
├── og-image.png    ← SNS 공유 썸네일 (1200×630)
└── README.md       ← 이 문서
```

## 1. 로컬에서 확인하기

파일을 더블클릭해도 되고, 로컬 서버로 열어도 됩니다.

```bash
cd web-tools/stock-calc
python3 -m http.server 8000
# 브라우저에서 http://localhost:8000/index.html
```

## 2. 배포하기 (무료, 카드 등록 없이 가능)

### 방법 A — Cloudflare Pages (추천: 속도·무료·한국 CDN 양호)
1. <https://dash.cloudflare.com> 가입 → 왼쪽 **Workers & Pages** → **Create** → **Pages** → **Upload assets**
2. 프로젝트 이름 입력(예: `stock-calc`) → `web-tools/stock-calc` **폴더째 드래그 앤 드롭**
3. Deploy → `https://stock-calc.pages.dev` 주소가 바로 발급됩니다.
4. 나중에 수정할 때는 같은 화면에서 **Create new deployment**로 폴더를 다시 올리면 됩니다.

### 방법 B — GitHub Pages (GitHub 연결이 되어 있으면 가장 편함)
1. 저장소를 하나 만들고 `index.html`, `privacy.html`, `og-image.png`를 루트에 올립니다.
2. 저장소 **Settings → Pages** → Source: `Deploy from a branch` → Branch: `main` / `/ (root)` → Save
3. 1~2분 뒤 `https://아이디.github.io/저장소이름/` 에서 열립니다.
   - 루트 사이트(`아이디.github.io`)로 쓰려면 저장소 이름을 `아이디.github.io`로 만듭니다.
   - 저장소 하위 경로로 올릴 경우 `index.html`의 `og:image`, `canonical`은 절대 주소로 바꿔 주세요.

### 방법 C — Vercel
1. <https://vercel.com> → **Add New → Project** → 폴더 업로드 또는 Git 저장소 연결
2. Framework Preset: **Other**, Build Command 없음, Output Directory: `.` → Deploy

### 도메인 연결 (선택, 연 1~2만 원)
- `.com`은 Cloudflare Registrar·가비아·Namecheap 등에서 연 1.5만 원 내외, `.kr`은 후이즈·가비아에서 등록합니다.
- Cloudflare Pages를 쓴다면 **Custom domains**에서 도메인만 추가하면 DNS·HTTPS 인증서가 자동 설정됩니다.
- 도메인을 따로 연결하면 아래 3곳을 새 주소로 바꿔 주세요. (현재는 GitHub Pages 주소 `https://yunhaer.github.io/stock-calc/`로 설정되어 있습니다.)
  - `index.html`의 `<!-- 배포 후 실제 주소로 바꿔 주세요 -->` 주석 아래 `og:url`
  - `index.html`의 `<link rel="canonical" href="./">` → `https://내도메인.com/`
  - `privacy.html`의 canonical

## 3. 배포 후 체크리스트

| 순서 | 할 일 | 이유 |
|---|---|---|
| 1 | `og:url`·`canonical`을 실제 도메인으로 교체 | 검색엔진 중복 페이지 방지, SNS 공유 미리보기 정상화 |
| 2 | Google Search Console + 네이버 서치어드바이저에 사이트 등록, `sitemap.xml` 제출 | 검색 노출 시작점 |
| 3 | 아래 `robots.txt`·`sitemap.xml` 파일을 루트에 추가 | 크롤링 허용·색인 요청 |
| 4 | Google Analytics(선택) 또는 Cloudflare Web Analytics 삽입 | 유입·체류 시간 확인 |
| 5 | 애드센스 신청 → 승인 후 광고 코드 삽입 | 수익화 |

### robots.txt (루트에 추가)
```
User-agent: *
Allow: /
Sitemap: https://내도메인.com/sitemap.xml
```

### sitemap.xml (루트에 추가)
```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url>
    <loc>https://내도메인.com/</loc>
    <changefreq>monthly</changefreq>
    <priority>1.0</priority>
  </url>
  <url>
    <loc>https://내도메인.com/privacy.html</loc>
    <changefreq>yearly</changefreq>
    <priority>0.3</priority>
  </url>
</urlset>
```

## 4. 애드센스 넣는 위치

`index.html` 안에 광고 자리 3곳이 점선 박스로 표시되어 있습니다. `class="ad-slot"`을 찾아 아래처럼 바꾸면 됩니다.

```html
<!-- 기존 -->
<div class="ad-slot" aria-hidden="true">
  <span>광고 영역</span>
  <small>Google AdSense 광고가 표시됩니다</small>
</div>

<!-- 교체 -->
<div class="ad-slot" style="min-height:auto;border:0;background:transparent;">
  <ins class="adsbygoogle"
       style="display:block"
       data-ad-client="ca-pub-XXXXXXXXXXXXXXXX"
       data-ad-slot="1234567890"
       data-ad-format="auto"
       data-full-width-responsive="true"></ins>
  <script>(adsbygoogle = window.adsbygoogle || []).push({});</script>
</div>
```

- 광고 자리: ① 제목(히어로) 아래 ② 계산기 3개 탭 아래(본문 중간) ③ FAQ 위
- 본문 중간 자리는 `ad-slot--inline` 클래스를 붙이면 250×250/336×280 크기에 맞춰집니다.
- **승인 전에는 광고 코드를 넣지 마세요.** 승인 뒤에 넣으면 됩니다.
- 승인 팁: FAQ·사용법 본문이 이미 1,500자 이상이라 기본 요건은 갖췄습니다. 승인 심사에서 `privacy.html`(개인정보처리방침)과 사이트 소개가 있는지 확인하므로 두 페이지를 함께 올려 주세요.

## 5. 계산 로직 요약 (검증용)

| 항목 | 공식 |
|---|---|
| 새 평균단가 | `(기존 수량 × 기존 평단가 + Σ(회차 수량 × 회차 단가)) ÷ 총 수량` |
| 목표 평단가까지 필요 수량 | `q = 보유수량 × (현재평단 − 목표평단) ÷ (목표평단 − 매수단가)` |
| 목표 수익률 도달가 | `매도가 = 평단가 × (1 + 목표수익률) ÷ (1 − 수수료율)` |
| 본전 매도가 | `평단가 ÷ (1 − 수수료율)` |
| 양도소득세 | `과세표준 = 실현손익 − 250만 원` → `20% + 지방소득세 2%` (과세표준 3억 초과분은 25% + 2.5%) |

### 자동 검증 결과
`web-tools/stock-calc-tests/`의 테스트 하네스(미니 DOM + QuickJS)로 실제 페이지 스크립트를 실행해 **88개 항목 전부 통과**했습니다.
다시 검증하려면: `python3 web-tools/stock-calc-tests/build_harness.py` 후 하네스를 QuickJS로 실행합니다.
검증 항목: 물타기/불타기 회차 누적, 금액↔수량 모드 환산, 목표 평단가 역산(불가능 케이스 포함), 수수료 반영 목표가·본전가, 양도세 3억 초과 구간, 국내주식 비과세·대주주 전환, 달러 입력·환율 환산, 손실·기본공제 이내 구간, 통화 토글 표시, 탭 전환, 복사·초기화, 빈 입력 방어.

## 6. 다음 확장 아이디어 (2호·3호)

- **배당금·배당소득세 계산기** — 같은 디자인으로 페이지 하나 추가, 내부 링크로 연결
- **환율·수수료 포함 실현손익 계산기** — 미국주식 매도 정산금 역산
- **연금저축·IRP 세액공제 계산기** — 12월에 검색량이 몰리는 주제
- 페이지를 늘릴수록 애드센스 승인과 검색 유입에 유리하므로, 1호가 색인되면 2호를 같은 도메인 하위 경로(`/dividend/`)로 붙이는 방식이 좋습니다.

## 7. 주의

- 이 사이트는 투자 권유가 아니며, 세금·수수료는 법령과 증권사 기준에 따라 달라질 수 있습니다. 모든 페이지 하단에 면책 문구를 유지해 주세요.
- 2026년 기준 세법(해외주식 양도소득세 22%, 기본공제 250만 원)으로 계산합니다. 세법이 바뀌면 `index.html`의 `calcTax` 함수와 `x-deduct` 기본값만 고치면 됩니다.
