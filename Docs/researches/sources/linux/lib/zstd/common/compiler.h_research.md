# Research: sources/linux/lib/zstd/common/compiler.h

## Purpose
`compiler.h` centralizes Zstd compiler, inline, attribute, prefetch, branch prediction, alignment, fallthrough, and sanitizer compatibility macros for the kernel port.

## Important APIs/Data Structures
- Inline and visibility macros: `INLINE_KEYWORD`, `FORCE_INLINE_ATTR`, `FORCE_INLINE_TEMPLATE`, `HINT_INLINE`, `MEM_STATIC`, and `FORCE_NOINLINE`.
- Target/prefetch macros: `TARGET_ATTRIBUTE`, `BMI2_TARGET_ATTRIBUTE`, `PREFETCH_L1`, `PREFETCH_L2`, `PREFETCH_AREA`, and `CACHELINE_SIZE`.
- Control/annotation macros: `LIKELY`, `UNLIKELY`, `ZSTD_UNREACHABLE`, `ZSTD_FALLTHROUGH`, `DONT_VECTORIZE`, `ZSTD_ALIGNOF`, and `ZSTD_ALIGNED`.
- Pointer helpers: `ZSTD_wrappedPtrDiff()`, `ZSTD_wrappedPtrAdd()`, `ZSTD_wrappedPtrSub()`, and `ZSTD_maybeNullPtrAdd()`.

## Control Flow
Most logic is preprocessor selection based on compiler, language mode, architecture, and sanitizer features. Runtime helpers are tiny inline functions for power-of-two checks and pointer arithmetic wrappers.

## Dependencies
It includes `<linux/types.h>` and `portability_macros.h`. It assumes `assert()` is available where `ZSTD_UNREACHABLE` and pointer helpers are used.

## Integration Points
Nearly every Zstd common/compress/decompress header depends on these macros to control inlining and compile-time specialization. BMI2-specific entropy paths use `BMI2_TARGET_ATTRIBUTE`; bitstream and memory code use branch prediction and alignment helpers.

## Risks
Compiler-feature detection is fragile across toolchains. `ZSTD_FALLTHROUGH` maps directly to `fallthrough`, relying on kernel annotation support in scope. Pointer-overflow sanitizer suppression is intentional for decompressor behavior, so removing it can introduce false-positive sanitizer failures.

## Test/Build Signals
Build with GCC and Clang, 32-bit and 64-bit targets, and sanitizer-enabled configurations. BMI2-capable x86 builds validate target attributes; non-x86 builds validate fallback prefetch and target macros.
