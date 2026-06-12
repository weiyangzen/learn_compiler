# Research: sources/llvm-project/compiler-rt/lib/rtsan/rtsan_flags.cpp

## Purpose
Initializes RTSan-specific and common sanitizer runtime flags from defaults, weak default-options hook, and the `RTSAN_OPTIONS` environment variable.

## Important APIs/Data Structures
Defines global `Flags __rtsan::flags_data`, weak `__rtsan_default_options`, `RegisterRtsanFlags`, and `InitializeFlags`. It uses `FlagParser`, `CommonFlags`, and entries generated from `rtsan_flags.inc`.

## Control Flow
Initialization sets common sanitizer defaults, overrides exit code to 43 and symbolizer path from `RTSAN_SYMBOLIZER_PATH`, registers RTSan and common flags, parses `__rtsan_default_options()`, parses `RTSAN_OPTIONS`, initializes common flags, reports unrecognized flags when verbose, and optionally prints help.

## Dependencies
Depends on `rtsan_flags.h`, sanitizer_common flag parser and common flags APIs, and environment access through sanitizer_common.

## Integration Points
`rtsan.cpp` calls `InitializeFlags` during runtime initialization. Tests override `__rtsan_default_options` in `rtsan_test_main.cpp` for faster and more predictable death tests.

## Risks
Common flag defaults affect process exit behavior and test expectations; exit code 43 is encoded in test utilities. Misspelled or stale flag definitions in `rtsan_flags.inc` affect parsing and documentation. Environment parsing order means `RTSAN_OPTIONS` overrides default options.

## Test/Build Signals
RTSan death tests expect `ExitedWithCode(43)`. Test main defaults disable symbolization, and Darwin-specific defaults affect test runtime speed and interceptor verification.

