# v0.4.3-beta 설치 연결 수정 · 2026-12-14

## 확인한 원인과 수정

1. 설치기가 `mcp.json`의 `command`와 `cwd`를 절대 경로로 바꿨습니다. Codex 로그에 `Agent Plugins stdio command must be a bare executable name or a contained ./ path` 오류가 기록되어 있었습니다. Node 실행기를 플러그인의 `bin/node.exe`에 포함하고 `./bin/node.exe`, `${PLUGIN_ROOT}` 경로를 사용하도록 수정했습니다.
2. Windows 패키징 과정에서 정식 `plugin.json`을 제거했습니다. 이 경우 Codex가 이전 형식의 오버레이를 읽어 `${PLUGIN_ROOT}`를 실제 경로로 확장하지 못했습니다. 정식 매니페스트를 유지합니다.
3. 설치기가 로컬 플러그인 목록만 만들고 Codex 캐시 설치와 활성화를 수행하지 않았습니다. 실제 새 프로필에서 `installed: false`, `enabled: false`가 확인되었습니다. 이제 Codex의 `plugin marketplace add`, `plugin add`, `plugin list` 명령을 사용해 설치 버전과 활성화를 확인합니다. 수동 TOML 편집은 사용하지 않습니다.

## 검증

- 전체 테스트: 203개 통과, 신규 설치 EXE 검사 1개는 아래 정책 차단으로 미완료.
- TypeScript 검사 통과. 전체 ESLint 검사 및 최종 설치기 변경 검사에서 오류 없음.
- 실제 Codex 프로세스로 이전 절대 경로 등록의 실패와 수정 설정의 성공을 확인했습니다.
- 현재 PC에서 수정 EXE로 v0.4.3-beta 업그레이드와 Codex 캐시 설치·활성화 완료.
- 기존 자료 313개 파일의 업그레이드 전후 SHA-256 해시 일치.
- 현재 등록된 Codex MCP 서버가 v0.4.3-beta, 도구 9개, `ui://saenggibu/studio.html` 리소스를 반환했습니다. `toolsError`는 null입니다.

현재 열려 있는 대화에 화면이 표시된 것을 검증한 것은 아닙니다. 실행 중인 Codex를 다시 시작한 뒤 Local 새 대화에서 순식이를 선택해 사용합니다.

## 신규 설치 검사 제한

새 폴더에 설치하는 EXE 검사에서는 이 PC의 Enterprise Code Integrity 정책이 unsigned `skia.win32-x64-msvc.node` 로드를 차단했습니다. 기존 설치본과 신규 복사본의 SHA-256 해시는 같았고 관련 Code Integrity 이벤트를 확인했습니다. 보안 정책을 변경하지 않았습니다.

그 때문에 검토용 EXE는 `--skip-install-test`로 빌드했으며 보고서의 `installerSmokeTestPassed`는 false입니다. 기존에 허용된 판독 도구를 사용하는 현재 PC의 업그레이드와 Codex 연결 검사는 통과했습니다. 완전 신규 PC 설치 성공까지 보증하는 검증 결과는 아닙니다. 정식 공개 전 별도 테스트 PC에서 `SOONSIK_TEST_INSTALLER`, `SOONSIK_TEST_CODEX`를 지정해 `pnpm test:installer`를 실행하세요.

## 주요 변경 파일

- `scripts/windows-installer/install.mjs`: 내부 실행기 배치, 저장된 설정으로 연결 검사, Codex 설치·활성화.
- `scripts/windows-installer/installed-mcp.mjs`: Codex가 지원하는 실행 경로 구성 및 검사.
- `scripts/windows-installer/codex-registration.mjs`: Codex 탐색과 공식 설치 명령 실행, 버전·활성화 검증.
- `scripts/windows-installer/build.mjs`: 정식 매니페스트 보존, 설치 도우미 포함, EXE 회귀 검사.
- `tests/windows-installer.test.mjs`: 경로·캐시 이동·실제 Codex 로더·설치 EXE 회귀 검사.
