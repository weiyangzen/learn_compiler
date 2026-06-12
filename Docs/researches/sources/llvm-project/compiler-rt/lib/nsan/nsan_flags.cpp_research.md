# Research: sources/llvm-project/compiler-rt/lib/nsan/nsan_flags.cpp

## Purpose
This file implements NSan flag defaults, parsing, and cached derived flag values.

## Important APIs/Data Structures
It defines weak `__nsan_default_options`, global `flags_data`, `Flags::SetDefaults`, `Flags::PopulateCache`, and `InitializeFlags`. The local `RegisterNSanFlags` macro-expands `nsan_flags.inc` into parser registrations.

## Control Flow
`InitializeFlags` sets common sanitizer defaults, overrides the external symbolizer path from `NSAN_SYMBOLIZER_PATH`, initializes NSan defaults, registers common and NSan-specific flags, parses weak default options, parses `NSAN_OPTIONS`, initializes common flags, optionally reports unrecognized flags and help text, and populates cached thresholds.

## Dependencies
The file depends on `sanitizer_common/sanitizer_flag_parser.h`, `sanitizer_flags.h`, and `nsan_flags.inc`.

## Integration Points
`__nsan_init` calls `InitializeFlags` before suppressions, platform initialization, interceptors, allocator setup, and stats setup. The weak default-options hook lets linked programs provide embedded defaults.

## Risks
Parsing order matters: weak defaults are intentionally overridden by environment options. `cached_absolute_error_threshold` must reflect final parsed values. Changing common flag initialization could alter symbolization, abort behavior, allocator behavior, or help output.

## Test/Build Signals
Successful runtime startup with varied `NSAN_OPTIONS` is the main signal. Useful checks include `help=1`, default option override behavior, `NSAN_SYMBOLIZER_PATH`, and threshold-sensitive diagnostics.
