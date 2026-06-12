# Research: sources/linux/lib/crypto/arm/chacha.h

## Purpose
This header is the ARM architecture dispatch layer for ChaCha and HChaCha. It chooses between scalar ARM assembly and NEON helpers based on build configuration, hardware capability, CPU model, buffer length, and SIMD availability.

## Important APIs/data structures
It declares `chacha_block_xor_neon()`, `chacha_4block_xor_neon()`, `hchacha_block_arm()`, `hchacha_block_neon()`, and `chacha_doarm()`. It defines the `use_neon` static key, `neon_usable()`, `chacha_doneon()`, `hchacha_block_arch()`, `chacha_crypt_arch()`, and `chacha_mod_init_arch()`.

## Control flow
`chacha_crypt_arch()` uses the scalar path when NEON is unavailable, not usable, or the request is one block or less. For larger requests it processes up to 4 KiB per SIMD section and delegates to `chacha_doneon()`, which uses four-block NEON chunks and a one-block tail. `hchacha_block_arch()` chooses scalar or NEON similarly. Initialization enables NEON except on Cortex-A7 and Cortex-A5, where comments prefer scalar performance and power.

## Dependencies
The header depends on crypto SIMD helpers, ARM CPU part detection, `elf_hwcap`, `HWCAP_NEON`, static keys, and the assembly files in this directory.

## Integration points
It is included by generic ChaCha code through the arch include path and linked with scalar and optional NEON objects by the Makefile.

## Risks
State counter updates happen in the wrapper after scalar calls and inside `chacha_doneon()` for NEON chunks. CPU-specific disablement is performance-sensitive. SIMD context checks are required for correctness.

## Test/build signals
Tests should compare scalar, NEON, and generic outputs for ChaCha12/20 and HChaCha, including short inputs, 4 KiB chunk boundaries, disabled NEON paths, and Cortex-A5/A7 policy if available.
