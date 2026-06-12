# Research: sources/llvm-project/compiler-rt/lib/builtins/aarch64/sme-libc-opt-memset-memchr.S

## Purpose
Implements optimized AArch64 assembly for SME streaming-compatible `memset` and `memchr` helper symbols.

## Important APIs/Data Structures
Exports `__arm_sc_memset` and `__arm_sc_memchr`. Register aliases cover destination/source, byte value, count, end pointers, ZVA state, and vector/scalar temporaries; SVE-specific code is conditionally used when available.

## Control Flow
`memset` handles tiny counts with scalar stores, medium counts with paired/vector stores, and long zero fills with optional DC ZVA cache-line zeroing before tail cleanup. `memchr` scans for a byte and returns a pointer to the first match or null, using vectorized comparisons where enabled and scalar/tail paths otherwise.

## Dependencies
Includes `../assembly.h`, uses AArch64 cache maintenance (`dc zva`) when not skipped, and conditionally uses SVE instructions based on `__ARM_FEATURE_SVE`.

## Integration Points
Integrated as the optimized implementation for symbols also provided by the C fallback file, selected by target features in the builtins build.

## Risks
Risks include cache-line/ZVA alignment errors, failing to preserve the exact byte semantics of `int c`, false memchr matches in vector masks, and feature-gated assembler compatibility.

## Test/Build Signals
Build signals include AArch64 assembler support and optional SVE/ZVA configuration. Tests should compare with libc for all byte values, zero length, unaligned buffers, long zero/nonzero fills, and memchr not-found/found-at-boundary cases.
