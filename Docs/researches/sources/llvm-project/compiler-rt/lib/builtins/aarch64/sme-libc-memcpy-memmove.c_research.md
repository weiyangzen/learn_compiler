# Research: sources/llvm-project/compiler-rt/lib/builtins/aarch64/sme-libc-memcpy-memmove.c

## Purpose
Provides C fallback implementations of SME streaming-compatible `memcpy`/`memmove` helpers.

## Important APIs/Data Structures
Exports `__arm_sc_memcpy` and `__arm_sc_memmove`. Uses simple `unsigned char *`/`const unsigned char *` pointer loops and `size_t` byte counts.

## Control Flow
`__arm_sc_memcpy` copies forward byte by byte and returns `dest`. `__arm_sc_memmove` compares destination and source addresses: it uses forward copy when non-overlapping or destination precedes source, otherwise reverse copy from the end to preserve overlapping ranges.

## Dependencies
Depends only on `<stddef.h>` and C pointer arithmetic; it intentionally avoids calling normal libc routines so it can serve as a runtime helper.

## Integration Points
Integrated as a portable fallback for SME-compatible libc helper symbols, while optimized assembly files can provide faster target-specific implementations under feature gating.

## Risks
Risks are overlap direction errors, pointer comparison assumptions, and performance: this C version is simple and correct-oriented compared with optimized assembly variants.

## Test/Build Signals
Build signals are successful C compilation for AArch64 runtime builds and symbol resolution when optimized assembly is not selected. Tests should compare behavior against standard libc for zero length, unaligned pointers, overlap, and boundary counts as applicable.
