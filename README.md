# 민화투

웹과 모바일에서 즐기는 민화투 게임입니다. 컴퓨터와 2~5인으로 하거나, 방을 만들어 친구들과 각자 폰으로 함께 할 수 있습니다.

- 게임 주소: https://yasudang-bit.github.io/minhwatu/
- 온라인 대국은 Firebase Realtime Database(익명 로그인)를 사용합니다. 방장 화면이 게임을 진행하고 `rooms/{방번호}/state`에 상태를 올리며, 다른 사람은 `rooms/{방번호}/actions`로 행동을 보냅니다.
