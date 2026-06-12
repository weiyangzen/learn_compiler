# Research: sources/linux/lib/crypto/arm64/sha1.h

## Purpose

This header hooks the arm64 SHA-1 Crypto Extension transform into the generic SHA-1 library.

## Important APIs/Data Structures

It defines the `have_ce` static key, declares `sha1_ce_transform()`, and provides `sha1_blocks()` plus `sha1_mod_init_arch()`.

## Control Flow

`sha1_blocks()` checks `have_ce` and `may_use_simd()`. If both are true, it enters `scoped_ksimd()` and calls the CE assembly transform. Otherwise it calls `sha1_blocks_generic()`. Initialization enables `have_ce` when `cpu_have_named_feature(SHA1)` is true.

## Dependencies

Dependencies include `<asm/simd.h>`, `<linux/cpufeature.h>`, static keys, the generic SHA-1 state type, and the CE assembly symbol.

## Integration Points

The generic SHA-1 implementation uses this header as its arm64 architecture override. `sha1-ce-core.S` provides the accelerated backend.

## Risks

The dispatch has only two paths, so a bad feature gate either executes unsupported SHA1 instructions or loses acceleration. SIMD-context correctness depends on `may_use_simd()` and `scoped_ksimd()`.

## Test and Build Signals

Signals include SHA-1 test vectors on SHA1 and non-SHA1 arm64 CPUs, static-key initialization coverage, and no failures when SIMD use is forbidden in the current context.
