# A Android take on visitation desk check

Confirms approved visitors at a secure facility desk. Written in Kotlin, targeting Android.

The desk captures a face and matches it to the pre-cleared visitor record before entry.

Biometrics are handled by the FaceOnLive engine; this repo is mostly glue around it.

## Build and run

1. Open the folder in Android Studio. There is no project file in here, so create an empty Android app and copy `app/` over.
2. Put `facerecognitionsdk.aar` in `libs/`. The release page has it.
3. Replace the license placeholder in `Check.kt` and run on a real arm64 phone. Emulators are no good for liveness.

## Files

- `app/build.gradle`
- `app/src/main/java/com/example/check/Check.kt`

## Gotchas

Use `FaceEngine.worker` or your own thread for every engine call. Calling it on the UI thread will freeze the screen.

## See also

For the full pipeline there's a reference agent at https://github.com/faceonlive/idv-agent that does document, face and liveness together.

Rough edges are mine; let me know and I'll patch them.
