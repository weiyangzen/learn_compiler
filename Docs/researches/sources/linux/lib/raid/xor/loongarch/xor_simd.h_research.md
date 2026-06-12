# Research: sources/linux/lib/raid/xor/loongarch/xor_simd.h

## Purpose

Declares LoongArch SIMD XOR kernels shared between the SIMD implementation and glue.

## Important APIs and Data Structures

- Conditionally declares `__xor_lsx_{2,3,4,5}` and `__xor_lasx_{2,3,4,5}`.
- Each prototype matches the low-level handler signature consumed by `DO_XOR_BLOCKS`.

## Control Flow

- No runtime flow; the header exposes raw SIMD functions that process destination plus one to four source buffers.
- The glue layer groups larger source counts and invokes these handlers under FPU protection.

## Dependencies

- Included by `xor_simd.c` and `xor_simd_glue.c`.
- Depends on LSX/LASX Kconfig symbols for declaration visibility.

## Integration Points

- Forms the ABI between two LoongArch XOR object files.
- Keeps raw SIMD entry points out of the generic XOR core.

## Risks

- A prototype mismatch would compile into incorrect calls or missing symbols.
- The header cannot enforce that callers hold the kernel FPU section.

## Test and Build Signals

- Build signal is successful linkage of LoongArch SIMD glue and implementation.
- Runtime behavior is validated indirectly through the registered LSX/LASX templates.
