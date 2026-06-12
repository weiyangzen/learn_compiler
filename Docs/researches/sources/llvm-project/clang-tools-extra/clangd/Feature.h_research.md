# Research: sources/llvm-project/clang-tools-extra/clangd/Feature.h

## Purpose
Declares clangd compile-time feature and version reporting helpers.

## Important APIs and Data Structures
Exports constants from generated `Features.inc` and declares `versionString()`, `platformString()`, and `featureString()`.

## Control Flow
Callers request strings describing the clangd version, host/target platform, and enabled/disabled compile-time feature flags.

## Dependencies
Depends on generated `Features.inc` and standard strings.

## Integration Points
Used by clangd initialization/logging/version reporting, including client-visible server information.

## Risks
The file name avoids `Features.h` due to a libstdc++ conflict; renaming can reintroduce portability trouble. Feature strings must stay aligned with generated macros.

## Test and Build Signals
Builds fail if `Features.inc` is missing or macros change. Tests can assert that version/platform/feature strings are non-empty and include expected flags for configured builds.
