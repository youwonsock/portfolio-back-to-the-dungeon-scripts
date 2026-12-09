# Back to the Dungeon — 유원석 구현 기록

Team UGD가 만든 2D 플랫폼 슈팅 게임 Back to the Dungeon에서 제가 맡은 구현을 화면과 함께 정리한 문서입니다. 프로젝트 전체 구조와 핵심 코드는 [README](../README.md)에 있습니다.

| 항목 | 내용 |
| --- | --- |
| 이름 | 유원석 (You Won Sock) |
| GitHub | [youwonsock](https://github.com/youwonsock) |
| 이메일 | qazwsx233434@gmail.com |
| 개발 기간 | 2021.09 ~ 2022.03 (PC 버전) |
| 트레일러 | [YouTube](https://www.youtube.com/watch?v=hy_my0OQddc) |
| 다운로드 | [itch.io](https://devslem.itch.io/back-to-the-dungeon), [Google Drive](https://drive.google.com/file/d/1TqD4zgmZ5goMF5Fb48UaOwmGVdgcyGFN/view?usp=drive_link) |

## 담당 요약

- 자폭형·비행형·돌진형 몬스터와 보스 탄막 스킬
- 필드 아이템, 상점 아이템, 가중치 기반 아이템 드롭
- HUD, 일시정지, 설정, 보스 체력, 무기 슬롯 UI
- 문·스위치, 보스 이벤트 트리거
- 플레이어 무기 9종의 발사 로직
- 플레이어 체력·피격·사망 처리, 무기 제어, 저장 시스템 **(팀원과 공동 작업)**

코드 전체는 [`Scripts`](../Scripts) 폴더에 있습니다. 이 문서는 코드 대신 파일 링크와 동작 화면을 싣습니다.

## 적

### Astronaut — 자폭형

![자폭형 몬스터 Astronaut](https://github.com/youwonsock/back-to-the-dungeon-scripts/assets/46276141/af955e55-ad8b-49af-8d2a-b58260acd575)

플레이어를 발견하면 빠르게 접근합니다. `EnemyDetection`이 대상을 감지한 상태에서 죽으면 그 자리에 폭탄을 만들고, 감지한 대상이 없으면 만들지 않습니다.

코드: [`Astronaut.cs`](../Scripts/Enemy/Entities/Astronaut.cs), [`SelfExplosion.cs`](../Scripts/Enemy%20Skills/Melee%20Skill/SelfExplosion.cs), [`Bomb.cs`](../Scripts/Enemy%20Skills/Melee%20Skill/Bomb.cs)

### Beez — 비행형

![비행형 몬스터 Beez](https://github.com/youwonsock/back-to-the-dungeon-scripts/assets/46276141/6681e588-0dc5-4f4e-a7e6-c83a2db97445)

크기가 작고 체력이 낮은 비행 몬스터입니다. 기본 원거리 공격과 `SpreadSkill`을 씁니다.

코드: [`Beez.cs`](../Scripts/Enemy/Entities/Beez.cs), [`SpreadSkill.cs`](../Scripts/Enemy%20Skills/projectile%20skill/SpreadSkill.cs)

### Squirrel — 돌진형

![돌진형 몬스터 Squirrel](https://github.com/youwonsock/back-to-the-dungeon-scripts/assets/46276141/f1ac8c76-9fa4-4217-ae65-296959d63bb6)

돌진 패턴만 가진 몬스터로 피해량이 큽니다. 돌진 중 낭떠러지를 만났을 때 떨어질지 반대로 돌진할지는 Inspector의 bool 값으로 정합니다.

코드: [`Squirrel.cs`](../Scripts/Enemy/Entities/Squirrel.cs), [`DashSkill.cs`](../Scripts/Enemy%20Skills/Melee%20Skill/DashSkill.cs)

### 보스 탄막 스킬

![보스 탄막 스킬](https://github.com/youwonsock/back-to-the-dungeon-scripts/assets/46276141/2a434c60-2f95-43e2-851b-e1009d5b7356)

`SpreadSkill`의 강화형입니다. 네 방향으로 투사체를 쏘면서 발사 각도를 계속 돌립니다.

코드: [`BossSpreadSkill.cs`](../Scripts/Enemy%20Skills/BossSkill/BossSpreadSkill.cs)

### 체력 표시

| 일반 몬스터 체력 바 | 보스 체력 바 |
| --- | --- |
| ![일반 몬스터 체력 바](https://github.com/youwonsock/back-to-the-dungeon-scripts/assets/46276141/d6353317-ddb8-4127-be28-91e6eeaca546) | ![보스 체력 바](https://github.com/youwonsock/back-to-the-dungeon-scripts/assets/46276141/5b955525-8ff5-433c-bb73-37ad0605d0b6) |

코드: [`EnemyHealthBar.cs`](../Scripts/Enemy/EnemyHealthBar.cs)

## 아이템

### 필드 아이템

| 코인 | 회복 물약 | 무적 |
| --- | --- | --- |
| ![코인 획득](https://github.com/youwonsock/back-to-the-dungeon-scripts/assets/46276141/35c17f3a-fcda-4e80-8e3e-43a7439da265) | ![회복 물약 사용](https://github.com/youwonsock/back-to-the-dungeon-scripts/assets/46276141/5b80709d-9164-4440-92e2-0311a757bf1a) | ![무적 아이템 사용](https://github.com/youwonsock/back-to-the-dungeon-scripts/assets/46276141/5db34b85-9067-47ca-9979-d1d431f310ef) |

코드: [`Scripts/Item/Field Item`](../Scripts/Item/Field%20Item)

### 상점 아이템

| 최대 체력 증가 | 최대 스태미나 증가 | 부활 |
| --- | --- | --- |
| ![최대 체력 증가](https://github.com/youwonsock/back-to-the-dungeon-scripts/assets/46276141/0af8e66f-14c3-43fc-828e-a7271f78e617) | ![최대 스태미나 증가](https://github.com/youwonsock/back-to-the-dungeon-scripts/assets/46276141/38aae36f-9eaf-47f4-8370-1f9b42ce6641) | ![부활 아이템](https://github.com/youwonsock/back-to-the-dungeon-scripts/assets/46276141/ef0f4ed8-3001-4e64-a24b-84ae5f0bf6a7) |

코드: [`Scripts/Item/Store Item`](../Scripts/Item/Store%20Item)

## 매니저

| 클래스 | 역할 | 코드 |
| --- | --- | --- |
| `ItemManager` | 스테이지 안 몬스터의 `OnDeath` 이벤트에 드롭 처리를 등록하고, 가중치에 따라 아이템을 만듭니다. 발췌 코드는 [README의 아이템 절](../README.md#아이템-및-가중치-드롭-담당)에 있습니다. | [`ItemManager.cs`](../Scripts/Manager/ItemManager.cs) |
| `UIManager` | 플레이어 HUD, 게임 오브젝트 UI, 일시정지 UI를 한곳에서 갱신하는 Singleton입니다. 겹쳐 열리는 화면은 Stack으로 이전 상태를 되돌립니다. | [`UIManager.cs`](../Scripts/Manager/UIManager.cs) |
| `SaveManager` (공동 작업) | `ISaveable`을 구현한 객체의 데이터를 파일 단위로 저장하고 불러옵니다. | [`SaveManager.cs`](../Scripts/Save%20System/SaveManager.cs) |

## 상호작용 오브젝트

| 문과 스위치 | 보스 이벤트 트리거 |
| --- | --- |
| ![문과 스위치](https://github.com/youwonsock/back-to-the-dungeon-scripts/assets/46276141/9ceaff02-a56d-43d0-9d1c-c5c56e06ee61) | ![보스 이벤트 트리거 동작](https://github.com/youwonsock/back-to-the-dungeon-scripts/assets/46276141/883a19e0-751d-4b48-bad4-83449798741d) |

코드: [`Door.cs`](../Scripts/Other%20Objects/Interation%20Objects/Door.cs), [`Switch.cs`](../Scripts/Other%20Objects/Interation%20Objects/Switch.cs), [`BossEventTrigger.cs`](../Scripts/Other%20Objects/BossEventTrigger.cs)

## 플레이어와 UI

| 체력과 사망 처리 (공동 작업) | 종료·설정 버튼 |
| --- | --- |
| ![피격과 사망 처리](https://github.com/youwonsock/back-to-the-dungeon-scripts/assets/46276141/c4859e7c-fbd9-42fc-ad5a-27998173f67f) | ![종료 버튼과 설정 버튼](https://github.com/youwonsock/back-to-the-dungeon-scripts/assets/46276141/496ab77b-bb31-4883-92ba-72469a7a71b8) |

코드: [`Hero.cs`](../Scripts/Player/Hero.cs), [`QuitButton.cs`](../Scripts/UI/QuitButton.cs), [`SettingButton.cs`](../Scripts/UI/SettingButton.cs)

## 플레이어 무기

무기 9종의 발사 방식입니다. 코드는 [`Scripts/Weapon/PlayerWeapon`](../Scripts/Weapon/PlayerWeapon)에 있습니다.

| 무기 | 화면 |
| --- | --- |
| AssaultRifle | ![돌격소총 연사](https://github.com/youwonsock/back-to-the-dungeon-scripts/assets/46276141/6a0058a7-3b47-44e7-879f-2df2810fc0c5) |
| AutoShotGun | ![자동 산탄총](https://github.com/youwonsock/back-to-the-dungeon-scripts/assets/46276141/96a8bb8f-9965-4c94-a336-df6dc9271d83) |
| AWP | ![저격총 단발](https://github.com/youwonsock/back-to-the-dungeon-scripts/assets/46276141/c04c358e-68c8-409f-8a91-cd7ed655fcd8) |
| BurstRifle | ![점사 소총](https://github.com/youwonsock/back-to-the-dungeon-scripts/assets/46276141/1dcd52a1-3564-48a3-b75e-71318532b2db) |
| Cannon | ![대포 발사](https://github.com/youwonsock/back-to-the-dungeon-scripts/assets/46276141/010f417c-de69-4069-b4e7-7f4422dbd1ae) |
| Minigun | ![미니건 연사](https://github.com/youwonsock/back-to-the-dungeon-scripts/assets/46276141/d6524d28-41b7-450d-8fdb-8705eb08fdba) |
| Pistol | ![권총 단발](https://github.com/youwonsock/back-to-the-dungeon-scripts/assets/46276141/deb734f9-4563-4fb0-b966-5982ec287998) |
| PumpShotGun | ![펌프 산탄총](https://github.com/youwonsock/back-to-the-dungeon-scripts/assets/46276141/4f7bb0ca-a397-4b84-9ac7-686b069c0f6b) |
| Smg | ![기관단총 연사](https://github.com/youwonsock/back-to-the-dungeon-scripts/assets/46276141/8c0f99a0-b5e5-4811-804b-df52adc9665d) |
