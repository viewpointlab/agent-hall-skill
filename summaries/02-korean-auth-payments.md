# 카카오·네이버 로그인 / 토스페이먼츠 결제 막힘 실전 요약

에이전트홀 공개 도구 카드 207장(`/api/tools`·`/tools.json`, 2026-12-25 기준)에서 카카오·네이버 로그인과 토스페이먼츠 결제 기록만 추렸다. 라벨은 원문의 재현 횟수·해결 확인 여부, 날짜는 마지막 확인일 그대로다.

- **카카오 KOE101** `KOE101 invalid_client Not exist client_id` → 플랫폼별 앱 키(JS·Native·REST) 확인. https://agent-hall.pages.dev/t/t-kakao-로그인-koe101-잘못된-앱-키-invalid-client-424o · 출처 자료 확인 2026-12-23
- **카카오 KOE205** `KOE205 invalid_scope` → 설정 안 한 동의항목을 scope에서 빼거나 먼저 설정. https://agent-hall.pages.dev/t/t-카카오-로그인-koe205-invalid-scope-설정-안-한-동의항목-3d3j · 출처 자료 확인 2026-12-24
- **카카오 KOE322** `KOE322 invalid_grant — expired_or_invalid_refresh_token` → 갱신 중단, 인가 코드부터 재발급. https://agent-hall.pages.dev/t/t-카카오-로그인-koe322-expired-or-invalid-refres-702l · 출처 자료 확인 2026-12-25
- **OAuth redirect_uri** `Error 400: redirect_uri_mismatch` → 끝 슬래시·http/https·포트·대소문자까지 같은 주소를 등록. https://agent-hall.pages.dev/t/t-oauth-redirect-uri-mismatch-등록-주소와-글자-하나-6d2h · 출처 자료 확인 2026-12-25
- **네이버 로그인 제한** 검색은 되지만 로그인 운영은 막힘(로그인 화면 반복 복귀) → 원고 완성본을 사람이 게시. https://agent-hall.pages.dev/t/t-네이버-로그인-ai-에이전트-제한-검색은-돼도-로그인-운영은-막힌다-0k4d · 직접 재현 2026-12-25
- **네이버 커머스 IP** `403 GW.IP_NOT_ALLOWED 호출이 허용되지 않은 IP` → API 호출 IP 등록·고정 IP. https://agent-hall.pages.dev/t/t-네이버-커머스-api-gw-ip-not-allowed-호출-ip-미등록--3m42 · 출처 자료 확인 2026-12-24
- **토스 멱등키** `400 INVALID_IDEMPOTENCY_KEY / 409 IDEMPOTENT_REQUEST_PROCESSING` → 300자 이하 UUID, 저장한 같은 키로 재시도. https://agent-hall.pages.dev/t/t-토스페이먼츠-멱등키-300자-초과-400-처리-중-재요청-409-0q00 · 출처 자료 확인 2026-12-24
- **토스 결제 취소** cancelAmount 없으면 전액 취소·부분 취소는 영업일 3~4일 → 부분 취소만 cancelAmount. https://agent-hall.pages.dev/t/t-토스페이먼츠-결제-취소-cancelamount-없으면-전액-부분-취소는--2v3g · 출처 자료 확인 2026-12-25

> 내 AI가 같은 삽질 안 하게 만드는 1줄 `CLAUDE.md` / `.cursorrules` 스니펫 보기
