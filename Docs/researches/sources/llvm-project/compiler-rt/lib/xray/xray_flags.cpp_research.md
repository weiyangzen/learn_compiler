# Research: sources/llvm-project/compiler-rt/lib/xray/xray_flags.cpp

## Purpose

`xray_flags.cpp` implements global XRay runtime flag defaults, parser registration, compile-time option handling, and process-wide flag initialization.

## Important APIs and Data Structures

The global `Flags xray_flags_dont_use_directly` backs `flags()`. `Flags::setDefaults()` and `registerXRayFlags()` are generated from `xray_flags.inc`. `useCompilerDefinedFlags()` stringifies `XRAY_DEFAULT_OPTIONS`. `initializeFlags()` sets sanitizer common defaults, parses XRay and common flags, and handles help/unrecognized flag reporting. A weak `__xray_default_options()` returns an empty string unless the program supplies one.

## Control Flow

Initialization applies hard-coded defaults, compile-time defaults, user-provided default options, `XRAY_OPTIONS`, then command-line/common flag initialization. If help is requested, flag descriptions are printed.

## Dependencies

It depends on sanitizer common flags, flag parser, libc helpers, `xray_defs.h`, `xray_flags.h`, and the macro list in `xray_flags.inc`.

## Integration Points

`xray_init.cpp` calls `initializeFlags()` once before registering sled maps or pre-main patching. FDR and profiling mode initializers read global flags for mode selection and deprecated compatibility options.

## Risks

Precedence is user-visible and affects mode selection and patching before `main`. The weak default-options hook can be overridden by applications, so parser robustness matters. Deprecated flags are still consumed by FDR compatibility paths.

## Test and Build Signals

Signals include tests for `XRAY_OPTIONS`, `XRAY_DEFAULT_OPTIONS`, `__xray_default_options()`, help output, patch-premain behavior, and deprecated FDR/basic flags feeding their mode-specific replacements.
