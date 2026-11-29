# 서동탄역 랜시티 · 공식 홍보 홈페이지

- 도메인: **서동탄랜시티10년.kr** (`xn--10-224ig9fuxg46qx1cx73bbde.kr`)
- 운영: 하우스링(HOUSE RING) · 임대·분양 상담 010-4825-7879
- 구성: 정적 HTML 1장(`index.html`) + `assets/` 이미지. 빌드 도구·프레임워크 없음.

## 파일

| 파일 | 설명 |
| --- | --- |
| `index.html` | 전체 페이지(HTML·CSS·JS 인라인). 수정은 원본 소스에서 |
| `assets/hero-01~04` | 상단 슬라이드(1920×1080) |
| `assets/gal-*` | 갤러리·입지 섹션 이미지(1400×1050 크롭) |
| `assets/plan-59a.jpg`, `plan-84a.jpg` | 타입별 평면도 |
| `assets/og-lancity.jpg` | 카카오톡·SNS 공유 이미지(1200×630) |
| `assets/favicon.png`, `logo-mark-gold.png` | 파비콘·로고 |
| `CNAME` / `robots.txt` / `sitemap.xml` | GitHub Pages 도메인·검색 설정 |

## 수정 방법 (원본 소스)

```
work/site-build/lancity.src.html    # 본문(HTML)
work/site-build/base.css            # 공통 디자인 시스템
work/site-build/extra.css           # 이 페이지용 추가 스타일
work/site-build/build_assets.py     # 이미지 리사이즈·OG 생성
work/site-build/build.py            # CSS 주입 → deploy/lancity-site 생성
```

```
python3 work/site-build/build_assets.py   # 이미지 소스가 바뀌었을 때만
python3 work/site-build/build.py
```

## GA4

`index.html` 상단 스크립트의 `var id=''` 에 측정 ID(`G-XXXXXXXXXX`)를 넣으면 수집이 시작됩니다.
현재는 ID가 비어 있어 아무것도 전송하지 않습니다.

## 배포 (GitHub Pages)

1. 새 저장소를 만들고 이 폴더 내용을 그대로 올립니다(`.nojekyll` 포함).
2. Settings → Pages → Branch `main` / root.
3. Custom domain에 `xn--10-224ig9fuxg46qx1cx73bbde.kr` 입력, Enforce HTTPS.
4. 도메인 등록기관에서 CNAME/A 레코드를 GitHub Pages로 연결.

## 콘텐츠 기준·주의

- 10년 민간임대, **10년 의무 실거주 아님** — 중간 전매·입주 후 전월세(전전세) 가능(조건은 계약서 확인).
- 임대보증금(현장 안내 기준): 59㎡ 4억 1,500만 원대 / 84㎡ 5억 5,200만 원대. **매매가 아님**.
- 출자금 총 1억 원 3회 분납: 계약일 5,000만 → 실시계획인가 후 4,000만 → 입주 시 1,000만(잔금 공제).
- 진행: 조합원 모집신고 수리, 2026-03-25 실시계획인가 접수, 2027 승인·착공 목표, 3차 잔여 100여 세대.
- HUG 보증은 '계획' 단계로 표기. 단기 시세차익 상품이 아니라는 문구 유지.
- 금지 문구: `010-8720-2916`, `031-637-0106`, 실명 `김경민`, `원스톱 케어`, `2호 입주 고객님`, `태양광`, `비바싱크`, `삼성TV`.
- **네이버 톡톡은 넣지 않는다**(`wfuyhez`는 텔루체 채널이라 상호 노출 위험). 연결은 전화 `010-4825-7879`·문자(`sms:+821048257879`)·상담신청 폼 세 가지로만 한다.
