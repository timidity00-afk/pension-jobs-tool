# 퇴직연금 채용 바로가기 (모바일 웹앱) - 설정 순서

이 앱은 자동 수집이 없는 정적 페이지라서 **인증키도, 자동 수집 설정 파일도 필요 없습니다.**
다른 앱과 별개로 **새 저장소**(예: pension-jobs-tool)에 올리세요.

1. GitHub에서 공개(Public) 저장소를 새로 만듭니다. (README 등 체크 항목은 모두 비움)
2. 이 폴더의 파일 전부(index.html, manifest.json, sw.js, icon 3개, README.md)를 Upload files로 올립니다.
3. Settings > Pages: Branch `main` / `(root)` 저장.
4. 1~2분 뒤 주소: https://계정이름.github.io/저장소이름/

- 검색어와 사이트는 `index.html` 위쪽 `KEYWORDS`, `SITES`, `ETC`에서 바꿉니다. (GitHub에서 파일을 열고 연필 아이콘으로 수정)
- 일부 사이트의 검색 주소가 바뀌어 열리지 않으면 `SITES`의 해당 줄 주소만 고치면 됩니다.
