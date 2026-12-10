# REQ-0001: 의존성 취약점 해소

- 상태: 완료
- 목표: pnpm audit의 moderate 이상 권고가 0건이 되고 타입 검사·빌드·테스트·데스크톱 패키징이 통과한다

## 완료 조건

- [x] `pnpm audit --audit-level moderate` 0건(하네스 security의 node-dependencies 통과).
- [x] `pnpm typecheck`, `pnpm build`, `pnpm test`(98/98) 통과.
- [x] `pnpm dist:win`으로 NSIS 설치본 생성, 패키징된 앱이 UI와 preload 브리지를 정상 로드.

## 결정

- 사용자 승인(하네스 REQ-0011 후속): 메이저 업그레이드 허용. electron 30→45, electron-builder 24→26, vite 5→8, @vitejs/plugin-react 4→6, concurrently 8→10, wait-on 7→9, @types/node 20→22(engines node>=22). TypeScript는 취약점과 무관해 5.x 최신 유지.
- electron-builder 26.18.0이 고정한 취약 하위 의존성은 `pnpm-workspace.yaml` overrides로 올림: tar ^8.1.7, minimatch ^11.0.8(9~11 범위), @electron/asar ^4.3.4, @electron/universal ^3.0.6. 상위가 고치면 지운다.
- `electron-builder-squirrel-windows`를 override `'-'`로 설치에서 뺐다. Windows 대상이 nsis라 쓰지 않고, 하위 temp > rimraf 2 > glob 7(취약, override 불가한 옛 API)을 끌어오기 때문. Squirrel 대상을 쓰려면 그 줄을 지운다.

## 현재 상태·다음 시작점

완료. 커밋·푸시는 하네스 REQ-0011 후속 일괄 작업에서 수행. macOS·Linux 패키징과 Web 체험판 서버 배포는 확인하지 않았다.

## 세션 이력

[sessions/](sessions/)에서 시각·도구별 기록을 확인한다. 최신: [2026-12-10_163402_UTC_claude_a4b874b6.md](sessions/2026-12-10_163402_UTC_claude_a4b874b6.md)
