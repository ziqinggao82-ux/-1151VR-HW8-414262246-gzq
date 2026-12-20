## 一、建立場景
背景是一張直式的藍天白雲圖，我把它放在 Main Camera 底下當子物件，Order in Layer 設成 -1 放在最後面。這樣相機往上移的時候，背景會一起跟著走，畫面不會出現空白。
## 二、製作雲朵平台
雲朵是玩家踩的平台。每朵雲都加上 Box Collider 2D 和 Rigidbody 2D，Rigidbody 2D 的 Body Type 設成 Kinematic，雲就不會受重力往下掉，但角色可以站在上面。因為雲朵上方有凸起的圓弧，我把碰撞框調成只蓋住雲底部比較平的部分，角色看起來才是站在雲上，而不是浮在半空中。我把雲做成 Prefab，再複製 7 朵，左右交錯排成一條往上爬的路。
## 三、製作角色與物理設定
貓身上加了 Rigidbody 2D，Gravity Scale 設成 3 增加沉重感，並勾選 Freeze Rotation Z，避免貓碰撞時翻滾。碰撞器用 Circle Collider 2D，我調整半徑和位置，讓圓形剛好包住貓的身體、底部對齊腳底。
## 四、製作角色控制器 PlayerController
跳躍：按 Space 時，用 AddForce 對角色施加向上的力。只有垂直速度為 0（站在雲上）時才能跳，避免在空中連跳。
左右移動：用左右方向鍵控制。原本也用 AddForce 推動，但在 FPS 較高的電腦上，每一幀都會多推一次，跳起來會往旁邊飛太遠。所以我改成直接設定水平速度，左右移動的速度固定，放開按鍵就會停下。
轉向：依照移動方向把 localScale.x 設成 1 或 -1，讓貓面向前進的方向。
掉落重來：角色掉到 y < -10 時，自動重新載入遊戲場景。
## 五、製作走路動畫
我把 cat_walk1～cat_walk3 三張圖一起拖到角色上，產生 Walk 動畫和 Animator Controller。腳本依照角色的移動速度調整 animator.speed：走路時播放動畫，停下來時動畫也會停止。
## 六、相機跟隨
我在 Main Camera 上加了 CameraController 腳本。每一幀把相機的 y 座標設成和玩家相同，x、z 保持不變，所以角色往上爬時畫面會跟著上升。
## 七、終點旗與場景切換
終點旗放在最上面那朵雲上，加上 Box Collider 2D 並勾選 Is Trigger。角色碰到旗子時，PlayerController 的 OnTriggerEnter2D 會被觸發，用 SceneManager.LoadScene 切換到過關畫面 ClearScene。ClearScene 裡放了寫著 CLEAR! 的過關圖，並用 ClearDirector 腳本偵測滑鼠點擊，點一下就回到 GameScene。

github: ziqinggao82-ux/-1151VR-HW8-414262246-gzq 
youtube: https://youtu.be/s9VUzlOVA5U

