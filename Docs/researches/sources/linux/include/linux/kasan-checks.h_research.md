# Research: sources/linux/include/linux/kasan-checks.h

## Purpose
`kasan-checks.h` provides explicit memory access check helpers for KASAN. It separates always-call-runtime checks from header-safe checks that depend on compiler instrumentation.

## Important APIs and Data Structures
The important APIs are `__kasan_check_read()`, `__kasan_check_write()`, `kasan_check_read()`, and `kasan_check_write()`. They accept a volatile pointer and access size and return whether the access is valid.

## Control Flow
For software KASAN modes (`CONFIG_KASAN_GENERIC` or `CONFIG_KASAN_SW_TAGS`), the `__kasan_check_*` functions are declared for runtime implementation. Otherwise they inline to `true`. `kasan_check_*` aliases the runtime helpers only when the compilation unit has `__SANITIZE_ADDRESS__`; otherwise it also returns `true`.

## Dependencies
The header depends only on `linux/types.h` and KASAN/compiler configuration macros.

## Integration Points
Low-level code can use `__kasan_check_*` when it intentionally needs KASAN validation even from an uninstrumented compilation unit. Header code should use `kasan_check_*` because it compiles safely when instrumentation is disabled.

## Risks
The comments warn not to use `__kasan_check_*` in headers. Hardware tag-based KASAN does not use these compiler-instrumentation-oriented annotations; callers needing byte checks across modes should use `kasan_check_byte()` from `kasan.h`.

## Test/Build Signals
Build signals include generic, software-tag, hardware-tag, and no-KASAN configurations. Runtime signals include explicit read/write checks catching invalid memory only in supported software KASAN modes.
