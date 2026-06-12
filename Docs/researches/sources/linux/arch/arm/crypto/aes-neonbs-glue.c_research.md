# Research: sources/linux/arch/arm/crypto/aes-neonbs-glue.c

## Purpose
Wraps the bit-sliced NEON AES assembly backend in CryptoAPI skcipher algorithms and supplies scalar fallbacks for cases the bit-sliced implementation does not handle efficiently.

## Important APIs/data structures
- Assembly declarations for `aesbs_convert_key()` and all `aesbs_*` mode routines.
- `struct aesbs_ctx`, `struct aesbs_cbc_ctx`, `struct aesbs_xts_ctx`: hold converted round keys plus fallback/tweak keys.
- Key setup: `aesbs_setkey()`, `aesbs_cbc_setkey()`, `aesbs_xts_setkey()`.
- Mode handlers: ECB via `__ecb_crypt()`, CBC encrypt/decrypt, CTR encrypt, and shared `__xts_crypt()`.
- Registration array `aes_algs[]` and lifecycle `aes_init()` / `aes_exit()`.

## Control flow
Key setup prepares a conventional AES key schedule, converts it to the bit-sliced representation, and stores any fallback keys needed for CBC encryption or XTS tweak/single-tail handling. ECB, CBC decrypt, CTR, and XTS iterate over a `skcipher_walk`, feeding full blocks or rounded 8-block chunks into the assembly backend inside `kernel_neon_begin/end`. CBC encryption is intentionally handled by the scalar fallback because it is not accelerated here. `__xts_crypt()` uses the fallback AES key to process tweak initialization and ciphertext stealing when the input length is not block-aligned. Module init checks for `HWCAP_NEON` before registering all skcipher algorithms.

## Dependencies
Depends on the generic AES library, CryptoAPI skcipher/scatterwalk/XTS helpers, and ARM NEON/SIMD support. It is selected by `CONFIG_CRYPTO_AES_ARM_BS` and linked with `aes-neonbs-core.S`.

## Integration points
Registers `ecb(aes)`, `cbc(aes)`, `ctr(aes)`, and `xts(aes)` driver variants with names ending in `-neonbs`. It bridges the NEON backend to the kernel crypto layer while using generic AES helpers where the bit-sliced engine is not appropriate.

## Risks
The split between accelerated and fallback code means correctness depends on handing boundary cases to the right path. Tail processing in CTR and XTS uses temporary buffers and scatterwalk remapping, which is error-prone. Feature gating only checks NEON, so assumptions about execution context must hold.

## Test/build signals
Build depends on `CONFIG_CRYPTO_AES_ARM_BS`; runtime registration requires `elf_hwcap & HWCAP_NEON`. Module metadata and aliases advertise coverage for ECB/CBC/CTR/XTS.
