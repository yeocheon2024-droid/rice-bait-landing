# 쌀 미끼 운영 — 랜딩 페이지

**지구상회** B2B 리드 수집 랜딩 페이지. 쌀 최저가 미끼상품 전략으로 식당·도시락·급식 사업자의 견적 요청을 구글시트와 텔레그램 영업 단톡방에 전달합니다.

에이전트 #24 (영업부). 상세 설계는 [디자인.md](디자인.md) 참조.

## 스택

- Cloudflare Pages + Functions
- Vanilla HTML / JS + Tailwind CDN
- Supabase (품목 데이터)
- 국세청 사업자정보 API
- Google Sheets API
- Telegram Bot

## 로컬 확인

정적 HTML만 필요하면 `index.html`을 브라우저로 바로 열거나, 간단한 서버로:

```bash
npx serve .
```

## 배포

- **GitHub**: `yeocheon2024-droid/rice-bait-landing` (public)
- **Cloudflare Pages**: 추후 연결 예정
- **도메인**: 사용자 구매 예정

## 보안

- API 키는 Cloudflare 환경변수에 저장. 코드에 절대 넣지 않음.
- 매입가·거래처 정보는 Supabase view에서 제외 (anon 읽기 불가).
- 견적 데이터는 구글시트(권한 지정)와 텔레그램 단톡방으로만 전달.
