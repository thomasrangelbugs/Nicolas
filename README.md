# ReceitApp

App mobile de receitas culinárias com **Flutter**, **Firebase Auth** e **Cloud Firestore**: CRUD de receitas e listas, timer de cozinha, tema claro/escuro e navegação por abas.

## Sobre

Cada usuário gerencia receitas e listas personalizadas com busca, validação de formulários, imagens por URL e timer com alarme sonoro. Interface **Material 3**.

## Requisitos

- **Flutter SDK** 3.3+ (canal stable)
- **Dart** 3.3+
- **Android Studio** (SDK + emulador) ou dispositivo físico
- Conta **Firebase** (Auth + Firestore)
- **Node.js** (opcional, para Firebase CLI / FlutterFire CLI)

## Como executar

Guia detalhado: [`ReceitasApp/COMO_RODAR.md`](ReceitasApp/COMO_RODAR.md)  
Configuração Firebase: [`ReceitasApp/MANUAL_FIREBASE.md`](ReceitasApp/MANUAL_FIREBASE.md)

Resumo:

```bash
cd ReceitasApp
flutter pub get
dart pub global activate flutterfire_cli
flutterfire configure
flutter run
```

Build APK:

```bash
cd ReceitasApp
flutter build apk --release
```

## Linguagem e tecnologias

- **Flutter / Dart**
- **Firebase Authentication** e **Cloud Firestore**
- **Provider** (estado), **GoRouter** (rotas), **Material 3**

## Estrutura do projeto

```
receitapp-flutter-firebase/
└── ReceitasApp/
    ├── lib/
    │   ├── main.dart, app.dart
    │   ├── screens/          # auth, receitas, listas, timer
    │   ├── services/         # Auth, Firestore
    │   ├── models/, controllers/, widgets/
    │   └── core/
    ├── android/
    ├── pubspec.yaml
    ├── COMO_RODAR.md
    └── MANUAL_FIREBASE.md
```

## Deploy / demonstração

App mobile — distribua o APK gerado ou publique na Play Store após assinatura.

## Limitações

- Exige projeto Firebase configurado (`google-services.json`, regras Firestore).
- Dados e autenticação dependem da nuvem Google.

## Repositório

[thomasrangelbugs/receitapp-flutter-firebase](https://github.com/thomasrangelbugs/receitapp-flutter-firebase)

## Autor

**Thomas Rangel Bugs** — [github.com/thomasrangelbugs](https://github.com/thomasrangelbugs)
