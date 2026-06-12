# Research: sources/llvm-project/compiler-rt/lib/builtins/aarch64/sme-libc-memset-memchr.c

## Purpose
Provides C fallback implementations of SME streaming-compatible `memset` and `memchr` helpers.

## Important APIs/Data Structures
Exports `__arm_sc_memset` and `__arm_sc_memchr`. Uses `unsigned char *` and `const unsigned char *` loops plus `size_t` counts.

## Control Flow
`__arm_sc_memset` writes the byte value to each destination byte and returns `dest`. `__arm_sc_memchr` scans byte by byte until it finds the requested value or count reaches zero, returning the matching pointer or null.

## Dependencies
Depends only on `<stddef.h>` and C pointer arithmetic; it intentionally avoids calling normal libc routines so it can serve as a runtime helper.

## Integration Points
Integrated as a portable fallback for SME-compatible libc helper symbols, while optimized assembly files can provide faster target-specific implementations under feature gating.

## Risks
Risks are byte-value truncation mistakes for `int c`, null return handling for `memchr`, and performance compared with assembly implementations.

## Test/Build Signals
Build signals are successful C compilation for AArch64 runtime builds and symbol resolution when optimized assembly is not selected. Tests should compare behavior against standard libc for zero length, unaligned pointers, overlap, and boundary counts as applicable.
