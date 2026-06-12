# Research: sources/linux/arch/arm/crypto/aes-ce-glue.c

## Purpose
Provides the CryptoAPI-facing C wrapper for the ARMv8 crypto-extension AES assembly engine, including key expansion, scatterwalk processing, mode registration, and runtime CPU feature gating.

## Important APIs/data structures
- Assembly entry declarations for all `ce_aes_*` routines plus `ce_aes_sub()` and `ce_aes_invert()`.
- `struct aes_block` and `struct crypto_aes_xts_ctx`: context storage for keys and XTS dual-key state.
- Key setup: `ce_aes_expandkey()`, `ce_aes_setkey()`, `xts_set_key()`.
- Mode handlers: `ecb_encrypt/decrypt`, `cbc_encrypt/decrypt`, `cts_cbc_encrypt/decrypt`, `ctr_encrypt`, `xts_encrypt/decrypt`.
- Module lifecycle: `aes_init()`, `aes_exit()`, `module_cpu_feature_match(AES, aes_init)`.

## Control flow
Key setup expands the forward key schedule and derives the inverse schedule for decryption using the assembly helpers. Each skcipher handler initializes a `skcipher_walk`, enters a loop over available full blocks, wraps each assembly call in `kernel_neon_begin/end`, and finalizes the walk with residual byte handling as needed. CBC-CTS and XTS paths split requests when tails span walk segments, using subrequests and `scatterwalk_ffwd()` to isolate the trailing special-case region. Module init registers the algorithm array only on CPUs advertising the AES feature.

## Dependencies
Depends on `crypto/aes.h`, `crypto/internal/skcipher.h`, `crypto/scatterwalk.h`, `crypto/xts.h`, ARM NEON/SIMD helpers, and `linux/cpufeature.h` / HWCAP feature bits. It is tightly coupled to the symbol ABI from `aes-ce-core.S`.

## Integration points
Registers CryptoAPI algorithms for ECB, CBC, CTS-CBC, CTR, and XTS using driver names tied to the CE backend. It is selected by `CONFIG_CRYPTO_AES_ARM_CE` and linked with `aes-ce-core.S` through the arch crypto Makefile.

## Risks
Residual-byte handling is mode-specific and split across walkers, temporary buffers, and subrequests; that is the highest regression surface. NEON use requires correct execution context and feature checks. Incorrect key inversion or round-count derivation would affect decryption and XTS tweak computation system-wide.

## Test/build signals
Build depends on `CONFIG_CRYPTO_AES_ARM_CE`. Runtime signals are successful `module_cpu_feature_match(AES, aes_init)` registration and the exported algorithm aliases/driver names. Failure on unsupported hardware returns `-ENODEV` from init.
