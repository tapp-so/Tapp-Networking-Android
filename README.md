# Tapp-Networking-Android

> [!WARNING]
> **This repository is archived and no longer maintained.** Do not add it to your app.

The Tapp Android SDK does not use this library. Android networking is part of the SDK itself, in the `Tapp-Core` module of [Tapp-Android](https://github.com/tapp-so/Tapp-Android).

To integrate Tapp on Android, follow the [Tapp-Android README](https://github.com/tapp-so/Tapp-Android#readme) and add one of its two artifacts:

- `Tapp-Native` for Tapp on its own
- `Tapp-Adjust` if your app uses Adjust

Both bring in `Tapp-Core`, including networking, automatically.

## History

This repository was an early, standalone version of the networking layer (request models and endpoint builders, without an HTTP client), published once as `1.0.0` in September 2025. That code was superseded by `Tapp-Core` and has not been updated since. The `1.0.0` tag remains available.
