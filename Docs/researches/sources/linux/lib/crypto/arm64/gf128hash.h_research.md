# Research: sources/linux/lib/crypto/arm64/gf128hash.h

## Purpose

This header provides arm64 acceleration hooks for GHASH and POLYVAL over GF(2^128), selecting ASIMD/PMULL implementations where available.

## Important APIs/Data Structures

It defines `NUM_H_POWERS` as 8 and static keys `have_asimd` and `have_pmull`. Assembly declarations include `pmull_ghash_update_p8()`, `polyval_mul_pmull()`, and `polyval_blocks_pmull()`. Architecture hooks include `polyval_preparekey_arch()`, `ghash_mul_arch()`, `polyval_mul_arch()`, `ghash_blocks_arch()`, `polyval_blocks_arch()`, and `gf128hash_mod_init_arch()`.

## Control Flow

Key preparation stores the raw POLYVAL key as the highest power and derives lower powers with PMULL when possible or generic multiplication otherwise. Single multiplication dispatches to PMULL, a GHASH-based ASIMD fallback, or generic code. Block processing uses `pmull_ghash_update_p8()` for GHASH and `polyval_blocks_pmull()` for POLYVAL when feature gates permit.

## Dependencies

Dependencies include `<asm/simd.h>`, `<linux/cpufeature.h>`, static keys, `struct polyval_elem`, `struct polyval_key`, `struct ghash_key`, and generic GHASH/POLYVAL helpers.

## Integration Points

The assembly files `ghash-neon-core.S` and `polyval-ce-core.S` supply the accelerated symbols. Generic GHASH/POLYVAL code uses these hooks when included for arm64.

## Risks

GHASH and POLYVAL use different bit/byte conventions; the fallback equivalence comments are important. Feature gates must distinguish ASIMD from PMULL support. Key-power ordering affects multi-block correctness.

## Test and Build Signals

Signals include GHASH and POLYVAL known-answer tests, AES-GCM/POLYVAL mode tests, PMULL and non-PMULL ASIMD fallback coverage, and generic parity for multi-block inputs.
