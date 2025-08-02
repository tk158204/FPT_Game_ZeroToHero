# 🎮 FPT Journey: From Zero to Hero

## 📖 Mô tả dự án
Game mô phỏng hành trình sinh viên FPT từ ngày nhập học đến tốt nghiệp. Người chơi sẽ trải nghiệm toàn bộ quá trình học tập, phát triển kỹ năng và xây dựng sự nghiệp tại FPT University.

## 📁 Cấu trúc dự án và tác dụng từng file/folder

### 🎮 Assets/
Thư mục chính chứa tất cả tài nguyên của game Unity.

#### 📂 Assets/Scripts/
Chứa tất cả mã nguồn C# của game.

##### 🎮 System/
- **GameManager.cs**: Quản lý trạng thái game chính, singleton pattern
- **SaveSystem.cs**: Hệ thống lưu/tải game, quản lý save files
- **AudioManager.cs**: Quản lý âm thanh (BGM, SFX, voice acting)

##### 💬 Dialogue/
- **DialogueManager.cs**: Quản lý hệ thống hội thoại Visual Novel

##### 👤 Player/
- **PlayerController.cs**: Điều khiển nhân vật chính, movement, interaction

##### 🤖 AI/
- **NPCController.cs**: Điều khiển NPC, AI behavior, dialogue

##### 🖥️ UI/
- **UIManager.cs**: Quản lý giao diện người dùng tổng thể
- **MainMenuUI.cs**: Giao diện menu chính (start, settings, quit)
- **DialogueUI.cs**: Giao diện hội thoại (text, character sprites, choices)

##### 📊 Data/
- **PlayerData.cs**: Lưu trữ dữ liệu người chơi (stats, inventory, progress)
- **ChapterData.cs**: Dữ liệu chapter (objectives, rewards, progression)
- **SkillData.cs**: Dữ liệu kỹ năng (technical, soft skills, levels)

##### 🛠️ Utils/
- **Constants.cs**: Hằng số game (configuration values, limits)
- **Helper.cs**: Hàm tiện ích (common utility functions)

#### 📂 Assets/Scenes/
Chứa tất cả các scene của game Unity.

##### 🎬 Core/
- **MainMenu.unity**: Scene menu chính với UI elements và background music

##### 📚 Chapters/
- **Chapter0_HomeToSchool.unity**: Scene Chapter 0 - Từ nhà đến cổng trường

#### 📂 Assets/Dialogue/
Chứa hệ thống hội thoại và kịch bản.

##### 📖 VN_Chapters/
- **Chapter0_Dialogue.json**: Hội thoại Chapter 0 - Từ nhà đến cổng trường

##### 🎯 Choices/
- **Chapter0_Choices.json**: Lựa chọn Chapter 0 - Từ nhà đến cổng trường

#### 📂 Assets/Audio/
Chứa tất cả tài nguyên âm thanh.

##### 🎵 BGM/
- **MainMenu_BGM.ogg**: Background music cho menu chính

##### 🔊 SFX/
- **UI_Click.ogg**: Sound effect khi click UI elements

#### 📂 Assets/Sprites/
Chứa tất cả hình ảnh và sprite.

##### 👤 Characters/
- **Player_Default.png**: Sprite nhân vật chính mặc định

##### 🖼️ Backgrounds/
- **Home_LivingRoom.png**: Background phòng khách nhà

#### 📂 Assets/Prefabs/
Chứa các prefab có thể tái sử dụng.

##### 🖥️ UI/
- **DialoguePanel.prefab**: Prefab panel hội thoại

#### 📂 Assets/Saves/
Chứa dữ liệu lưu game.

- **SaveSlot1.json**: File lưu game slot 1 (offline mode)

### 📄 ProjectSettings.txt
File cấu hình dự án Unity với thông tin:
- Project Name, Version, Unity Version
- Build Settings (PC, Android, iOS)
- Quality Settings (Anti Aliasing, Texture Quality)
- Audio Settings (Sample Rate, DSP Buffer)

## 🎯 Tác dụng chính của từng thành phần:

### 🎮 GameManager.cs
- **Singleton Pattern**: Đảm bảo chỉ có 1 instance trong game
- **State Management**: Quản lý trạng thái game (MainMenu, Playing, Paused, etc.)
- **Chapter Progression**: Theo dõi tiến độ chapter hiện tại
- **Manager Coordination**: Điều phối các manager khác (UI, Audio, Save)

### 💾 SaveSystem.cs
- **Data Persistence**: Lưu trữ dữ liệu người chơi
- **JSON Serialization**: Chuyển đổi dữ liệu thành JSON
- **Multiple Save Slots**: Hỗ trợ nhiều slot lưu game
- **Auto Save**: Tự động lưu theo thời gian

### 🎵 AudioManager.cs
- **BGM Management**: Quản lý nhạc nền theo scene/chapter
- **SFX Control**: Phát sound effects
- **Volume Control**: Điều chỉnh âm lượng
- **Audio Pooling**: Tối ưu hiệu suất âm thanh

### 💬 DialogueManager.cs
- **Visual Novel System**: Hệ thống hội thoại kiểu Visual Novel
- **Branching Dialogue**: Hội thoại phân nhánh theo lựa chọn
- **Character Emotions**: Hiển thị biểu cảm nhân vật
- **Text Animation**: Hiệu ứng text typing

### 👤 PlayerController.cs
- **Character Movement**: Di chuyển nhân vật
- **Interaction System**: Tương tác với NPC và objects
- **Stats Management**: Quản lý chỉ số người chơi
- **Inventory Control**: Quản lý túi đồ

### 🤖 NPCController.cs
- **AI Behavior**: Hành vi AI của NPC
- **Dialogue Trigger**: Kích hoạt hội thoại
- **Schedule System**: Lịch trình NPC
- **Emotion Display**: Hiển thị cảm xúc NPC

### 🖥️ UIManager.cs
- **UI State Management**: Quản lý trạng thái UI
- **Screen Transitions**: Chuyển đổi màn hình
- **HUD Updates**: Cập nhật thông tin hiển thị
- **Menu Navigation**: Điều hướng menu

### 📊 PlayerData.cs
- **Stats Storage**: Lưu trữ GPA, skills, experience
- **Progress Tracking**: Theo dõi tiến độ chapter
- **Achievement System**: Hệ thống thành tích
- **Relationship Data**: Dữ liệu mối quan hệ

### 📚 ChapterData.cs
- **Chapter Information**: Thông tin chapter (objectives, rewards)
- **Progression Logic**: Logic tiến độ chapter
- **Unlock System**: Hệ thống mở khóa chapter
- **Completion Tracking**: Theo dõi hoàn thành

### 🛠️ Utils/
- **Constants.cs**: Định nghĩa hằng số game (GPA limits, skill caps)
- **Helper.cs**: Hàm tiện ích (text formatting, math calculations)

## 🎨 Visual & Audio Assets:

### 🎵 Audio Files
- **BGM**: Background music cho từng scene/chapter
- **SFX**: Sound effects cho UI, environment, character actions

### 🖼️ Sprite Files
- **Characters**: Sprite nhân vật với các biểu cảm khác nhau
- **Backgrounds**: Hình nền cho các scene (nhà, trường, campus)

### 🎮 Prefab Files
- **UI Elements**: Các component UI có thể tái sử dụng
- **Dialogue System**: Prefab cho hệ thống hội thoại

## 💾 Save System:
- **JSON Format**: Dữ liệu lưu dưới dạng JSON
- **Player Progress**: Tiến độ người chơi, chapter hiện tại
- **Stats Data**: Chỉ số, kỹ năng, thành tích
- **Timestamp**: Thời gian lưu cuối cùng

## 🚀 Development Workflow:
1. **Scripts/**: Phát triển logic game
2. **Scenes/**: Thiết kế màn hình và environment
3. **Dialogue/**: Viết kịch bản và lựa chọn
4. **Audio/**: Thêm âm thanh và nhạc
5. **Sprites/**: Tạo hình ảnh và animation
6. **Prefabs/**: Tạo components tái sử dụng
7. **Saves/**: Test hệ thống lưu game

## 📝 Next Steps:
- Implement core gameplay mechanics
- Add more chapters and dialogue
- Create character sprites and backgrounds
- Add audio assets
- Build and test on target platforms 