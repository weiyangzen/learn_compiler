# Research: sources/linux/lib/crc/arm/crc-t10dif.h

## Purpose
Provides the ARM-specific CRC-T10DIF dispatch layer included by `crc-t10dif-main.c`.

## Important APIs/Data Structures
- Defines static keys `have_neon` and `have_pmull`.
- Declares `crc_t10dif_pmull64()` and `crc_t10dif_pmull8()`.
- Overrides `crc_t10dif_arch()` and defines `crc_t10dif_mod_init_arch()`.

## Control Flow
`crc_t10dif_arch()` checks length, `may_use_simd()`, and hardware static keys. With PMULL it runs the direct PMULL64 assembly kernel under `scoped_ksimd()`. With NEON but no PMULL and length above one chunk, it runs the PMULL8-style folding kernel into a temporary 16-byte buffer, then finishes using `crc_t10dif_generic()`. Otherwise it falls back to generic.

## Dependencies
Depends on ARM HWCAP values, `<asm/simd.h>`, static branches, and the assembly symbols from `arm/crc-t10dif-core.S`.

## Integration Points
Included through the `-I$(src)/$(SRCARCH)` path when `CONFIG_ARM` and `CONFIG_CRC_T10DIF_ARCH` select the ARM object in the CRC Makefile.

## Risks
Static key setup must match actual CPU features. The SIMD-gated path must never run in contexts where kernel SIMD is disallowed. The temporary-buffer fallback is easy to break if its intermediate format stops matching the generic finishing step.

## Test/Build Signals
Build signal is `crc-t10dif-main.o` compiling with this header and ARM core assembly linked. Runtime signal is KUnit CRC-T10DIF success across PMULL, NEON-only, and fallback paths.
