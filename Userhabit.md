
## Userhabit Manual Guide
 - 해당 샘플앱은 유저해빗 안드로이드 API 가이드 이해를 돕기 위함 입니다.
----

### Userhaibt Use API
- MainApplication.class
  - Userhabit.start()
  - Userhabit.setDebug()
  - Userhabit.setManualActivityMode()
  - Userhabit.setExcludingClasses()
  - Userhabit.setSessionEndTime()
  - Userhabit.enableDeviceRandomID()

- MainActivity.class
  - Userhabit.setViewPager()
  - Userhabit.activityStart()
  - Userhabit.activityStop()

- ImageViewer.class
  - Userhabit.addScrollView()
  - Userhabit.setScreen()

- PhotoDetailFragment.class
  - Userhabit.setScreen()

- Android Manifest.xml
  - 인터넷, 네트워크, 알람 권한 추가
  - 서비스 등록.
  - targetSDK 28+ 아파치 리콰일러 등록

#### 자세한 API 활용은 법은 아래 url을 참조해주세요.
https://www.userhabit.io/ko/documentations/sdk_android#guide_android

----

### Use Architecture
 #### MVVM with databinding

----

### Use Library
 #### Retrofit
 #### Glide

