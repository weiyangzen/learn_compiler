# Research: sources/linux/arch/x86/crypto/aria-avx.h

## Purpose
This header defines the shared interface between ARIA x86 vector assembly files and their glue modules. It centralizes parallel-block sizing and the function-pointer table used for runtime dispatch across AVX, AVX2, and AVX512/GFNI implementations.

## Important APIs/Data Structures
- Parallel-width constants:
  - `ARIA_AESNI_PARALLEL_BLOCKS` / `_SIZE` for 16-way AVX.
  - `ARIA_AESNI_AVX2_PARALLEL_BLOCKS` / `_SIZE` for 32-way AVX2.
  - `ARIA_GFNI_AVX512_PARALLEL_BLOCKS` / `_SIZE` for 64-way AVX512.
- Function prototypes for all exported assembly entry points, including AES-NI and GFNI variants.
- `struct aria_avx_ops`, a runtime dispatch table holding 16-way, 32-way, and 64-way encrypt/decrypt/CTR callbacks.

## Control Flow
- This file has no executable logic; its role is to let glue modules populate `struct aria_avx_ops` based on CPU features and then call the selected assembly routines.
- The parallel-size macros are used by request-walking code to decide chunk sizes and request-context buffer sizes.

## Dependencies
- Includes `linux/types.h`.
- Relies on `ARIA_BLOCK_SIZE` being visible before inclusion; that constant comes from ARIA crypto headers rather than this file.

## Integration Points
- Included by `aria_aesni_avx_glue.c`, `aria_aesni_avx2_glue.c`, and `aria_gfni_avx512_glue.c`.
- Function names and widths must remain in sync with the assembly symbol exports.
- `struct aria_avx_ops` is the cross-file contract that lets higher-priority modules reuse lower-width kernels as fallbacks.

## Risks
- The header depends on a transitive definition of `ARIA_BLOCK_SIZE`; if include order changes, this header can stop compiling.
- Any mismatch between the prototypes here and the actual assembly calling convention would break runtime dispatch in ways the compiler cannot validate deeply.
- The dispatch table permits null function pointers if a glue module forgets to populate a required width.

## Test/Build Signals
- Compilation of the glue modules validates that all prototypes and width constants are consistent.
- The staged 16/32/64-way structure is a strong signal that the implementation intentionally supports fallback chunking rather than one monolithic kernel per module.
