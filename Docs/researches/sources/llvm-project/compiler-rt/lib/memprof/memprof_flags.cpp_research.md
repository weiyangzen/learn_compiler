# Research: sources/llvm-project/compiler-rt/lib/memprof/memprof_flags.cpp

## Purpose
Implements MemProf runtime flag defaults, registration, and initialization from compile-time defaults, user default options, environment options, and sanitizer_common flags.

## Important APIs/Data Structures
Important APIs include `Flags::SetDefaults`, `RegisterMemprofFlags`, `InitializeFlags`, and `MaybeUseMemprofDefaultOptionsCompileDefinition`. The global storage is `memprof_flags_dont_use_directly`.

## Control Flow
Initialization sets MemProf defaults, creates a flag parser, registers common sanitizer flags and MemProf-specific flags, applies compile-time default options, weak/default option strings, and environment-derived options, then validates common flags.

## Dependencies
Depends on `memprof_flags.h`, sanitizer flag parser, sanitizer common flags, and weak symbols such as `__memprof_default_options_str`. It macro-includes `memprof_flags.inc`.

## Integration Points
Integrates with `memprof_rtl.cpp` early initialization, allocator behavior, profile output selection, shadow gap protection, atexit behavior, and text/raw dump configuration.

## Risks
Risks include option precedence mistakes, defaults that change output format or memory protection, and flags being read before `InitializeFlags` runs. Compile-time default strings must be valid parser input.

## Test/Build Signals
Build signals are successful macro expansion of all `MEMPROF_FLAG` entries. Tests should parse `MEMPROF_OPTIONS`, weak/default option strings, and verify defaults for dump-at-exit, text/raw profile, histogram-related behavior, and shadow-gap protection.

## Additional Notes
Additional notes: The parser precedence is explicit: compiled runtime defaults, compiler-provided default option string, user `__memprof_default_options`, and finally `MEMPROF_OPTIONS`. The file also overrides common sanitizer defaults for symbolizer path, malloc context size, TLS get-addr interception, and exit code before MemProf-specific parsing.
