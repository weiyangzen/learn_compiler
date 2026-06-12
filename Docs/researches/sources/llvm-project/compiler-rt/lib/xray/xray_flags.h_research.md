# Research: sources/llvm-project/compiler-rt/lib/xray/xray_flags.h

## Purpose

`xray_flags.h` declares the global XRay runtime flag structure and initialization entry points.

## Important APIs and Data Structures

`struct Flags` is generated from `xray_flags.inc`. The header declares the weakly-overridable C function `__xray_default_options()`, global storage `xray_flags_dont_use_directly`, `registerXRayFlags()`, `useCompilerDefinedFlags()`, `flags()`, and `initializeFlags()`.

## Control Flow

The header has no standalone flow, but it defines the data read by startup and mode-selection code. `initializeFlags()` must run before code reads `flags()` for patching or log-mode decisions.

## Dependencies

It depends on sanitizer flag parser and internal-definition headers, and on `xray_flags.inc` for the field list.

## Integration Points

`xray_init.cpp`, FDR logging, profiling logging, and architecture-neutral patching code all include this header to read options such as `patch_premain`, `xray_mode`, and page-size override.

## Risks

The global accessor returns mutable process-wide state, so initialization order matters. The C default-options hook must remain ABI-compatible for instrumented programs that define it.

## Test and Build Signals

Signals include successful macro expansion for every flag, correct weak-symbol override behavior, and startup tests showing flags are initialized once before pre-main patching or log-mode registration.
