# eDM 이미지·소스 저장소

외부 매체로 보내는 eDM의 이미지와 HTML 소스를 보관합니다.
메일 안의 이미지는 이 저장소의 공개 주소(URL)로 불러옵니다.

## 폴더 규칙

```
매체/발송일_주제/
  edm.html      ← 발송용 HTML (이미지 주소가 들어간 최종본)
  images/       ← 이 메일에 쓰는 이미지
```

- **매체**: 영문 소문자 (예: `etnews` 전자신문, `stibee` 자체 뉴스레터)
- **발송일_주제**: `YYYYMMDD_영문-주제` (예: `20261203_agentic-commerce-report`)
- 파일 이름은 영문 소문자·숫자·`-`·`_`만 씁니다. 한글·띄어쓰기는 주소가 깨질 수 있어요.
- 한 번 발송한 메일의 이미지는 **지우거나 덮어쓰지 않습니다.** 이미 받은 메일의 이미지가 바뀌거나 사라집니다. 수정이 필요하면 `_v2`처럼 새 이름으로 올립니다.

## 이미지 주소 만드는 법

```
https://cdn.jsdelivr.net/gh/{계정}/{저장소}@main/{매체}/{발송일_주제}/images/{파일명}
```

예시:

```
https://cdn.jsdelivr.net/gh/x2beespt-maker/edm-assets@main/etnews/20261203_agentic-commerce-report/images/c_cover.png
```

## 발송 이력

| 발송일 | 매체 | 주제 | 폴더 |
|---|---|---|---|
| 2026-12-03 | 전자신문 | 국내 쇼핑몰 에이전틱 커머스 준비도 조사 2026 | `etnews/20261203_agentic-commerce-report` |
