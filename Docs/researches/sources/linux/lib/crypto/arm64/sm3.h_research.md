# Research: sources/linux/lib/crypto/arm64/sm3.h

## Purpose

This header provides the arm64 SM3 dispatch layer, selecting between generic, NEON, and SM3 Crypto Extension block transforms.

## Important APIs/Data Structures

It defines static keys `have_neon` and `have_ce`, declares `sm3_neon_transform()` and `sm3_ce_transform()`, and provides `sm3_blocks()` plus `sm3_mod_init_arch()`.

## Control Flow

`sm3_blocks()` checks ASIMD availability and SIMD usability. Inside `scoped_ksimd()`, it prefers `sm3_ce_transform()` when the SM3 CPU feature is present; otherwise it calls `sm3_neon_transform()`. If ASIMD or SIMD context is unavailable, it calls `sm3_blocks_generic()`. Initialization enables `have_neon` from ASIMD and `have_ce` from SM3.

## Dependencies

Dependencies include `<asm/simd.h>`, `<linux/cpufeature.h>`, static keys, generic SM3 state definitions, and the companion assembly symbols.

## Integration Points

The generic SM3 library uses this header for arm64 acceleration. `sm3-neon-core.S` and `sm3-ce-core.S` provide the selected transforms.

## Risks

The dispatch hierarchy must avoid executing SM3 instructions on ASIMD-only CPUs. SIMD gating is required for both NEON and CE paths.

## Test and Build Signals

Signals include SM3 known-answer tests on generic, NEON, and CE paths, feature-detection coverage, and fallback tests when SIMD use is disabled.
