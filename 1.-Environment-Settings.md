0. **This app is developed with Android Studio ver.2024.3.1 Meerkat**

1. **Create Firebase Project**
* Please refer this public documents: https://firebase.google.com/docs?hl=ko

2. **AndroidManifast.xml**, add the code below:

`<uses-permission android:name="android.permission.INTERNET"/>`

`<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" android:maxSdkVersion="32"/>`

* The first code is that you must have it in order to use Firebase and Chat GPT.
* The second code is needed to use PDFBox and you must place glyphlist.txt on a specific path. (refer: linkhttps://github.com/apache/pdfbox)

**3. Add libraries**

PATH: _app → Gradle Scripts → build.gradle(Module:app)_ 

`dependencies `
`{`
    `// Firebase BOM`
    `implementation(platform(libs.firebase.bom))`
    `implementation(libs.google.firebase.auth)`
    `implementation(libs.firebase.firestore)`
    `implementation(libs.firebase.database)`
    `implementation(libs.firebase.analytics)`
    `// Google Play Services`
    `implementation(libs.play.services.auth)`
    `// OkHttp`
    `implementation(libs.okhttp)`
    `// PDFBOX`
    `implementation(libs.pdfbox.android)`
`}`

