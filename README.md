# GitHub Stats · yonghwan1998

[GitHub Overview](https://github.com/yonghwan1998)에 표시하는 통계와 사용 언어 카드를 자동 생성합니다.

![GitHub 통계](generated/overview.svg)
![사용 언어](generated/languages.svg)

## 자동 갱신

- 매일 UTC 00:00(한국 시간 오전 9시)에 실행하도록 설정했습니다. GitHub Actions 상황에 따라 시작이 지연될 수 있습니다.
- 수동 실행: Actions → Generate Stats Images → Run workflow
- 결과 파일: main 브랜치의 `generated/overview.svg`, `generated/languages.svg`
- 인증: 저장소 Actions secret `ACCESS_TOKEN`
- 개인 저장소의 읽기 권한: Contents, Administration, Metadata → Read-only
- 토큰은 코드를 수정하는 데 사용하지 않습니다. 카드 커밋은 저장소의 `GITHUB_TOKEN`으로 수행합니다.

## 집계 기준

별·포크·언어는 소유한 비포크 저장소를 기준으로 집계합니다. 언어 비율은 코드 용량 기준이며, 기여 수는 연도별 기여 캘린더를 합산합니다. 변경 줄 수는 조회 가능한 저장소에서 본인이 작성한 커밋의 추가·삭제 줄을 합산하고, 조회 수는 최근 14일 기준입니다. 접근 권한과 GitHub API 응답에 따라 일부 저장소 통계는 제외될 수 있습니다.

## 출처

[todayis-sunny/github-stats-transparent](https://github.com/todayis-sunny/github-stats-transparent)를 바탕으로 구성했으며, 원본 프로젝트는 [jstrieb/github-stats](https://github.com/jstrieb/github-stats)입니다.

이 포크에서는 일일 실행·main 브랜치 게시, 접근 불가 저장소 처리, 카드 렌더링 전 공통 집계 완료, `stargazerCount` 조회를 적용했습니다. 원본 [GPL-3.0 라이선스](LICENSE)를 유지합니다.
