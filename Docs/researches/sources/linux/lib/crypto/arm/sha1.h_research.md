# Research: sources/linux/lib/crypto/arm/sha1.h

## Purpose

This ARM-specific SHA-1 header wires the generic crypto library to ARM scalar, NEON, and Crypto Extension block transforms. It provides the architecture override used by the shared SHA-1 implementation.

## Important APIs/Data Structures

It declares `sha1_block_data_order()`, `sha1_transform_neon()`, and `sha1_ce_transform()`. The static keys `have_neon` and `have_ce` record boot-time feature availability. The local `sha1_blocks()` function is the dispatch point for block compression.

## Control Flow

`sha1_blocks()` checks `CONFIG_KERNEL_MODE_NEON`, `have_neon`, and `may_use_simd()`. If SIMD is usable it enters `scoped_ksimd()` and chooses `sha1_ce_transform()` when SHA1 Crypto Extensions are present, otherwise `sha1_transform_neon()`. If SIMD is unavailable, it calls the scalar `sha1_block_data_order()`. `sha1_mod_init_arch()` enables the static keys from `elf_hwcap` and `elf_hwcap2`.

## Dependencies

It depends on `<asm/simd.h>`, ARM hardware capability bits `HWCAP_NEON` and `HWCAP2_SHA1`, jump labels, and the generic SHA-1 types already visible to the including translation unit.

## Integration Points

The generic SHA-1 library includes this header via the architecture hook mechanism and uses `sha1_blocks` as its compression backend. The assembly files in the same directory provide the declared symbols.

## Risks

Feature detection must exactly match the instructions used by each backend. `may_use_simd()` and `scoped_ksimd()` are required for correctness in kernel contexts where NEON may be disabled.

## Test and Build Signals

Build coverage should include ARM with and without `CONFIG_KERNEL_MODE_NEON`. Runtime signals are correct SHA-1 vectors on scalar-only, NEON-only, and SHA1-CE systems, plus absence of static-key or SIMD context warnings.
