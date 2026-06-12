# Research: sources/linux/lib/zstd/common/zstd_deps.h

## Purpose
`zstd_deps.h` is the dependency abstraction layer for the Linux kernel zstd port. It replaces libc-like functions with kernel-safe or builtin equivalents and conditionally exposes allocation, 64-bit division, assertions, debug printing, and integer support needed by selected zstd modules.

## Important APIs/Data Structures
- Common definitions include Linux `NULL`, integer limits, `size_t`, and wrappers `ZSTD_memcpy()`, `ZSTD_memmove()`, and `ZSTD_memset()` mapped to compiler builtins.
- When `ZSTD_DEPS_NEED_MALLOC` is set, `ZSTD_malloc()`, `ZSTD_free()`, and `ZSTD_calloc()` are defined, but allocation always fails in this kernel configuration.
- When `ZSTD_DEPS_NEED_MATH64` is set, `ZSTD_div64()` wraps `div_u64()`.
- When `ZSTD_DEPS_NEED_ASSERT` is set, `assert(x)` maps to `WARN_ON(!(x))`.
- When `ZSTD_DEPS_NEED_IO` is set, `ZSTD_DEBUG_PRINT()` maps to `pr_debug()`.
- `ZSTD_DEPS_NEED_STDINT` is a no-op because the needed integer support already comes from common dependencies.

## Control Flow
The header is controlled by feature macros set before inclusion. Each dependency group has its own include guard so multiple modules can request different capabilities without redefining already-provided symbols.

## Dependencies
- Linux headers used conditionally include `linux/limits.h`, `linux/stddef.h`, `linux/math64.h`, `linux/kernel.h`, and `linux/printk.h`.
- Compiler builtins provide memory operations without libc.

## Integration Points
- All listed zstd common and compression files use the memory wrappers instead of direct libc calls.
- `fse_compress.c` requests `ZSTD_DEPS_NEED_MATH64` for frequency normalization division.
- Debug and error paths may request assert or IO dependencies through other headers.
- Kernel zstd callers must use static or caller-provided workspaces because allocation wrappers return `NULL`.

## Risks
- Any imported upstream zstd code that assumes `ZSTD_malloc()` succeeds will fail in this kernel port.
- Macro-request ordering matters; modules must define the appropriate `ZSTD_DEPS_NEED_*` before including the header.
- `assert()` as `WARN_ON()` reports but does not abort like userspace assertions, so debug-only assumptions must not be relied on for safety.

## Test/Build Signals
- Builds without libc validate that all required dependency groups are requested explicitly.
- Compression paths using normalization validate `ZSTD_div64()` availability.
- Debug builds validate assert and print mappings without introducing production-only dependencies.
