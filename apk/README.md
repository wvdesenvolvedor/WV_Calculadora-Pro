# WV Calculadora — base do APK

Código-fonte do aplicativo Android WV Calculadora. A versão web é o `index.html` na raiz e usa a mesma base de `apk/app/assets/index.html`.

## Estrutura
- `app/assets/index.html` — calculadora (histórico, modo científico, número por extenso)
- `app/src/com/wv/calculadora/MainActivity.java` — WebView Android
- `app/AndroidManifest.xml` — pacote `com.wv.calculadora`, nome na tela "WV Calculadora", minSdk 24, targetSdk 34
- `app/res/` — cores e adaptive icon (PNGs dos ícones gerados a partir da logo amarela WV Calculadora)
- `build.sh` — compilação manual com aapt2 + javac + d8 + zipalign + apksigner

## Como compilar
Requer JDK 17 e Android SDK (platform 34 + build-tools 34). Ajuste os caminhos no início do `build.sh` e rode `bash build.sh`. APK assinado com chave de debug (sideload).
