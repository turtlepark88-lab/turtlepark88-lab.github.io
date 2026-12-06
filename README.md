# 최저가정보원 허브

`https://turtlepark88-lab.github.io/` — 최저가정보원의 루트 허브 정적 페이지입니다.

## 구성

| 파일 | 역할 |
| --- | --- |
| `index.html` | 허브 페이지. 네이버 서치어드바이저 소유 확인 메타 태그(`naver-site-verification`) 포함 |
| `robots.txt` | 전체 크롤링 허용 + 사이트맵 위치 |
| `sitemap.xml` | 루트 페이지와 `/price-calc/`, `/installment-calc/` 목록 |
| `favicon.svg` | 사이트 아이콘 |
| `installment-calc/` | 2호 계산기 (일시불 vs 무이자 할부). `index.html`·`og.png`·`favicon.svg` |

## 연결 대상

- 1호: 가전·생활 실구매가 & 유지비 계산기 — https://turtlepark88-lab.github.io/price-calc/
- 2호: 일시불 vs 무이자 할부 계산기 — https://turtlepark88-lab.github.io/installment-calc/
- 최저가정보원 특가 비교 블로그 — https://goldmoneytree-us.blogspot.com/
- 개인정보처리방침 — https://goldmoneytree-us.blogspot.com/p/blog-page.html

## 배포

GitHub Pages, `main` 브랜치 `/ (root)` 배포.

```bash
git add -A && git commit -m "루트 허브 페이지 배포" && git push origin main
```
