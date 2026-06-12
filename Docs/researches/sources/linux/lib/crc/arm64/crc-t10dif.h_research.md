# Research: sources/linux/lib/crc/arm64/crc-t10dif.h

## Purpose
Provides arm64-specific dispatch for CRC-T10DIF acceleration.

## Important APIs/Data Structures
- Defines static keys `have_asimd` and `have_pmull`.
- Declares `crc_t10dif_pmull_p8()` and `crc_t10dif_pmull_p64()`.
- Overrides `crc_t10dif_arch()` and `crc_t10dif_mod_init_arch()`.

## Control Flow
The dispatch function uses the generic path unless input is at least one PMULL chunk and kernel SIMD is allowed. With PMULL it calls the direct P64 assembly path. With ASIMD only and more than one chunk, it folds into a 16-byte buffer with the P8 assembly path and finalizes using `crc_t10dif_generic()`.

## Dependencies
Depends on arm64 named CPU features, `<asm/simd.h>`, static branches, and the arm64 T10DIF assembly file.

## Integration Points
Included by `crc-t10dif-main.c` when the Makefile selects arm64 CRC-T10DIF architecture optimization.

## Risks
The ASIMD fallback and PMULL direct path must remain mathematically equivalent to the generic implementation. Incorrect use outside SIMD-safe contexts can corrupt vector state or fail in interrupt paths.

## Test/Build Signals
Build signals include optimized arm64 CRC-T10DIF object linkage. Runtime signals are KUnit CRC-T10DIF reference comparisons and interrupt-context fallback behavior.
