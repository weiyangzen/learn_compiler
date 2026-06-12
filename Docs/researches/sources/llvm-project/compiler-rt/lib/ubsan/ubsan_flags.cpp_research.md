# Research: sources/llvm-project/compiler-rt/lib/ubsan/ubsan_flags.cpp

## Purpose

`ubsan_flags.cpp` initializes and parses UBSan runtime flags from defaults, weak default-options hooks, environment variables, and sanitizer-common flags.

## Important APIs and Data Structures

Key APIs are `Flags::SetDefaults()`, `RegisterUbsanFlags()`, `InitializeFlags()`, global `ubsan_flags`, and weak `__ubsan_default_options()`.

## Control Flow

Initialization sets sanitizer-common defaults, applies `UBSAN_SYMBOLIZER_PATH`, sets UBSan-specific defaults from `ubsan_flags.inc`, registers common and UBSan flags with `FlagParser`, parses `__ubsan_default_options()`, then parses `UBSAN_OPTIONS` and finalizes common flags.

## Dependencies

It depends on `ubsan_platform.h`, `ubsan_flags.h`, sanitizer common flags/parser APIs, environment access helpers, and the X-macro entries in `ubsan_flags.inc`.

## Integration Points

`ubsan_init.cpp` calls this before reports are emitted. Handlers later consult `flags()` for policies such as `halt_on_error`, stack traces, suppressions, and unsigned-overflow silence.

## Risks

Preinit-array contexts cannot always call libc `getenv()`, so `GetFlag()` has platform-sensitive behavior. Parse order matters because environment options override weak defaults. Unknown flag reporting depends on common verbosity.

## Test and Build Signals

Build signals are parser registration compiling with all `UBSAN_FLAG` entries. Runtime signals include `UBSAN_OPTIONS` taking effect, default options being honored, symbolizer path override, help text output, and unsigned-overflow reports being silenced when configured.
