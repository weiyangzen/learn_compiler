# Research: sources/linux/arch/x86/crypto/Kconfig

## Purpose
This Kconfig file defines the x86-specific accelerated crypto algorithm menu and the configuration symbols that enable architecture-optimized cipher, AEAD, and block-mode implementations.

## Important APIs/Data Structures
- Top-level menu: `menu "Accelerated Cryptographic Algorithms for CPU (x86)"`.
- Relevant symbols in this subset: `CRYPTO_AES_NI_INTEL` and `CRYPTO_AEGIS128_AESNI_SSE2`.
- Supporting symbols in the same file establish the broader x86 crypto matrix: Blowfish, Camellia, CAST5/6, Serpent, SM4, Twofish, and ARIA variants.
- Each symbol encodes dependencies (`depends on 64BIT`, etc.), `select` relationships (`CRYPTO_AEAD`, `CRYPTO_SKCIPHER`, `CRYPTO_LIB_AES`, `CRYPTO_LIB_GF128MUL`), and help text describing required CPU features.

## Control Flow
Kconfig evaluation presents the menu and enables architecture-specific objects when the corresponding config symbol is selected and dependency expressions hold. For the listed source files, `CRYPTO_AES_NI_INTEL` controls the AES-NI/VAES AES, CTR, XCTR, XTS, and GCM objects, while `CRYPTO_AEGIS128_AESNI_SSE2` controls the AEGIS-128 AES-NI/SSE4.1 implementation.

## Dependencies
- Depends on standard Kconfig infrastructure and symbol propagation through `select`/`imply`.
- Couples to object lists in `arch/x86/crypto/Makefile`.
- The CPU-feature expectations in help text must match the actual runtime feature checks in glue code.

## Integration Points
- This file is the configuration front door for the x86 crypto assembly/glue implementations in this subset.
- `CRYPTO_AES_NI_INTEL` directly gates inclusion of `aes-ctr-avx-x86_64.S` and `aes-gcm-aesni-x86_64.S` through the Makefile.
- `CRYPTO_AEGIS128_AESNI_SSE2` gates `aegis128-aesni-asm.S` and `aegis128-aesni-glue.c`.

## Risks
- Mismatch between help text, dependency expressions, and real runtime requirements can expose unsupported code paths or hide valid accelerators.
- `select` chains can force in dependencies broadly; maintenance errors propagate beyond this directory.

## Test/Build Signals
- Primary signal is correct Kconfig visibility and successful object inclusion/exclusion during kernel configuration.
- Build regressions typically appear as undefined references or impossible config combinations after symbol changes.
