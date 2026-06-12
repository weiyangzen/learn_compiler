# Research: sources/linux/arch/arm/crypto/aes-ce-core.S

## Purpose
Implements the NEON/ARMv8-crypto assembly fast paths for AES ECB, CBC, CTS-CBC, CTR, XTS, and helper transforms used by the ARM crypto-extension AES driver.

## Important APIs/data structures
- Core block helpers ending in `aes_encrypt`, `aes_decrypt`, `aes_encrypt_4x`, `aes_decrypt_4x`.
- Exported mode entry points: `ce_aes_ecb_encrypt/decrypt`, `ce_aes_cbc_encrypt/decrypt`, `ce_aes_cbc_cts_encrypt/decrypt`, `ce_aes_ctr_encrypt`, `ce_aes_xts_encrypt/decrypt`.
- Key/tweak helpers: `ce_aes_xts_init`, `ce_aes_sub`, `ce_aes_invert`.
- Assembly macros `enc_round`, `dec_round`, `do_block`, and 4x variants structure round execution.

## Control flow
The file sets up reusable AES round macros over `aese/aesd/aesmc/aesimc`, then builds single-block and 4-way block primitives that choose 10/12/14 rounds based on the supplied round count. Mode entry points wrap those primitives in loops over block counts, maintaining IV/counter/tweak state in registers. CTR and XTS paths include partial-block or tweak-handling logic tailored for the glue layer’s walkers.

## Dependencies
Requires an ARMv8-A assembler target with `crypto-neon-fp-armv8` enabled and uses generic assembly helpers from `asm/assembler.h`. The calling convention and symbol set are matched exactly by `aes-ce-glue.c`.

## Integration points
This is the compute engine for `aes-ce-glue.c`, which provides keys, round counts, scatterwalk iteration, and CryptoAPI registration. The helper exports `ce_aes_sub` and `ce_aes_invert` support key schedule derivation in the glue layer.

## Risks
This code is register-dense and mode-specific; off-by-one block handling or tweak/counter mistakes would produce silent cryptographic corruption. It assumes the caller brackets use with `kernel_neon_begin/end` and passes correctly expanded keys and round counts.

## Test/build signals
Build signal is successful assembly with ARMv8 crypto instructions enabled. Runtime validation comes indirectly from the glue module registering algorithms and producing correct mode behavior across ECB/CBC/CTS/CTR/XTS test vectors.
