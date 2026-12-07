# Directorio Dolorense: consumo de una API local

App Flutter que consume una API REST local hecha en Node, con CRUD de negocios de Dolores Hidalgo.

**Autor:** Jonathan Venancio Aguilar Hernandez  
**Materia:** Desarrollo Móvil Integral · UTNG  
**Basado en:** Manual paso a paso con TDD del Prof. Anastacio Rodríguez García

## Descripción

Para esta actividad armé el "Directorio Dolorense", un directorio de negocios de Dolores Hidalgo. El repo tiene dos partes: `api/` (un servidor en Node, sin dependencias, solo con el módulo `http`) y `app/` (Flutter), que lo consume con `http` y hace el CRUD completo con favoritos.

La app se probó con TDD usando un cliente falso, así que las pruebas no necesitan el servidor prendido. La URL base no está escrita a fuego: se elige por plataforma y se puede cambiar con `--dart-define=API_URL`.

## Estructura del proyecto

```text
directorio_dolores/
  api/
    server.js
  app/
    pubspec.yaml
  app/lib/
    main.dart
  app/lib/datos/
    config_api.dart  negocios_api.dart
  app/lib/dominio/
    excepciones.dart  negocio.dart
  app/lib/presentacion/
    negocios_viewmodel.dart  pantalla_negocios.dart
  app/test/
    negocio_test.dart  negocios_api_test.dart  viewmodel_test.dart
```

## Cómo correrlo

Todo esto se corre desde la terminal de Visual Studio Code, parado en la carpeta de la app (`app/`). El repo trae solo el código (`lib/`, `test/` y `pubspec.yaml`), por eso el primer paso es generar la plataforma Android:

```bash
cd app
flutter create .
flutter pub get
flutter test
flutter run                                        # emulador (usa http://10.0.2.2:3000)
flutter run --dart-define=API_URL=http://TU-IP:3000   # celular real
```

`flutter create .` no pisa el código de `lib/`; solo agrega las carpetas `android/`, `ios/` y las demás que faltan. Si `flutter pub get` se queja de alguna versión, borra esa línea del `pubspec.yaml` y mete el paquete con `flutter pub add`, que siempre elige una versión compatible.

### Configuración de Android

En `app/android/app/src/main/AndroidManifest.xml`:

```xml
<uses-permission android:name="android.permission.INTERNET"/>
<application
    android:usesCleartextTraffic="true"   <!-- SOLO para desarrollo; en producción usa https -->
    ...>
```

El emulador de Android ve tu computadora como `10.0.2.2`, no como `localhost` (si te sale "Connection refused" es por eso). Con un celular real usas la IP de tu computadora y los dos tienen que estar en la misma red Wi‑Fi.

## API local (Node)

Necesitas Node.js 18 o superior (`node --version`). En una terminal:

```bash
cd api
node server.js
```

Con el servidor corriendo, en otra terminal corres la app desde `app/`.

## Generar el APK para el teléfono

Ya con la configuración de Android lista, desde la misma carpeta:

```bash
cd app
flutter build apk
```

El archivo queda en `build\app\outputs\flutter-apk\app-release.apk`. Lo pasas al teléfono (cable USB, Drive o como prefieras), lo abres y aceptas instalar apps de origen desconocido. Igual, con el teléfono conectado y la depuración USB activa, puedes correrla directo con `flutter run`.

## Capturas de la app funcionando

Capturas tomadas en el celular con la app corriendo:

<img src="capturas/app/app_1.jpg" alt="Lista de negocios con favoritos" width="240">
<img src="capturas/app/app_2.jpg" alt="Alta de un negocio nuevo" width="240">
<img src="capturas/app/app_3.jpg" alt="Directorio con la lista de favoritos" width="240">

## Pruebas con TDD, ronda por ronda

Cada ronda sigue el ciclo del manual: primero la prueba falla en rojo porque el código todavía no existe, luego se escribe lo mínimo para que pase en verde y al final se ordena sin romper nada.

### Ronda 1. La API local (la cocina)

**Código:** `api/server.js`

Esta ronda no trae archivo de pruebas propio; se checa que todo siga en verde con `cd app && flutter test`.

### Ronda 2. El modelo Negocio (Dart puro)

**Código:** `app/pubspec.yaml`, `app/lib/dominio/negocio.dart`, `app/lib/dominio/excepciones.dart`

**Pruebas:** `app/test/negocio_test.dart`

```bash
cd app
flutter test test/negocio_test.dart
```

🔴 **Rojo** (la prueba falla porque el código todavía no existe)

![Fase 2 en rojo](capturas/fases/fase_02_rojo.png)

🟢 **Verde** (con el código de la ronda la prueba pasa)

![Fase 2 en verde](capturas/fases/fase_02_verde.png)

### Ronda 3. El cliente HTTP con MockClient

**Código:** `app/lib/datos/negocios_api.dart`

**Pruebas:** `app/test/negocios_api_test.dart`

```bash
cd app
flutter test test/negocios_api_test.dart
```

🔴 **Rojo** (la prueba falla porque el código todavía no existe)

![Fase 3 en rojo](capturas/fases/fase_03_rojo.png)

🟢 **Verde** (con el código de la ronda la prueba pasa)

![Fase 3 en verde](capturas/fases/fase_03_verde.png)

### Ronda 4. Conectar app y API de verdad

**Código:** `app/lib/datos/config_api.dart`

Esta ronda no trae archivo de pruebas propio; se checa que todo siga en verde con `cd app && flutter test`.

### Ronda 5. El ViewModel y los 5 estados

**Código:** `app/lib/presentacion/negocios_viewmodel.dart`

**Pruebas:** `app/test/viewmodel_test.dart`

```bash
cd app
flutter test test/viewmodel_test.dart
```

🔴 **Rojo** (la prueba falla porque el código todavía no existe)

![Fase 5 en rojo](capturas/fases/fase_05_rojo.png)

🟢 **Verde** (con el código de la ronda la prueba pasa)

![Fase 5 en verde](capturas/fases/fase_05_verde.png)

### Ronda 6. La pantalla y la prueba final

**Código:** `app/lib/presentacion/pantalla_negocios.dart`, `app/lib/main.dart`

Esta ronda no trae archivo de pruebas propio; se checa que todo siga en verde con `cd app && flutter test`.

### Suite completa en verde

Al terminar todas las rondas corrí `flutter test` sobre el proyecto completo y pasaron todas las pruebas.

![Suite de pruebas completa en verde, con el nombre del autor](capturas/flutter_test_final.png)

![Todas las pruebas en verde, corridas con --concurrency=1](capturas/fases/fase_final_verde.png)

## Nota

El código está tal cual viene en el manual. Lo único que cambié fue la sangría, que venía con espacios especiales del Word y rompe el YAML y Dart.
