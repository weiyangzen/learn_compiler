# Research: sources/linux/arch/arm/crypto/Kconfig

## Purpose
Declares ARM-specific accelerated CryptoAPI configuration options for AES-GCM with crypto extensions, bit-sliced NEON AES, and crypto-extension AES block modes.

## Important APIs/data structures
- `CRYPTO_GHASH_ARM_CE`: AEAD AES-GCM using ARMv8 crypto extensions.
- `CRYPTO_AES_ARM_BS`: NEON bit-sliced AES for ECB/CBC/CTR/XTS.
- `CRYPTO_AES_ARM_CE`: ARMv8 crypto-extension AES for ECB/CBC/CTS/CTR/XTS.
- Shared dependency pattern: `depends on KERNEL_MODE_NEON`, `select CRYPTO_*` library pieces.

## Control flow
Kconfig presents a menu and, when an option is enabled, causes the corresponding objects in `Makefile` to build and register their algorithms at module init. The help text also documents algorithm coverage and fallback behavior, especially for the bit-sliced implementation.

## Dependencies
Depends on NEON availability in kernel mode and selects generic CryptoAPI libraries such as `CRYPTO_LIB_AES`, `CRYPTO_LIB_GF128MUL`, `CRYPTO_AEAD`, or `CRYPTO_SKCIPHER`.

## Integration points
Feeds directly into `arch/arm/crypto/Makefile`, which maps each symbol to the relevant core/glue object pair. It also advertises driver behavior to kernel integrators through help text.

## Risks
Misconfiguration can build drivers whose runtime feature checks still reject the hardware. The bit-sliced help text makes clear that some operations fall back to scalar/table code, so performance and side-channel properties are mode-dependent.

## Test/build signals
Primary signal is Kconfig symbol visibility and successful selection of dependent libraries. Runtime loadability is later gated by module init feature checks in the glue sources.
