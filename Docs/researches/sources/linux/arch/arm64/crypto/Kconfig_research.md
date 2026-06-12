# Research: sources/linux/arch/arm64/crypto/Kconfig

## Purpose
This Kconfig file exposes the arm64 accelerated crypto algorithm options, mainly AES, GHASH, and SM4 implementations that use ARMv8 Crypto Extensions or NEON.

## Important APIs/data structures
The main data structures are the `config` entries such as `CRYPTO_GHASH_ARM64_CE`, `CRYPTO_AES_ARM64_CE_BLK`, `CRYPTO_AES_ARM64_NEON_BLK`, `CRYPTO_AES_ARM64_BS`, and `CRYPTO_AES_ARM64_CE_CCM`. Each entry declares dependencies like `KERNEL_MODE_NEON`, selects supporting crypto library symbols, and documents the algorithm/mode coverage.

## Control flow
Kconfig presents these symbols in the "Accelerated Cryptographic Algorithms for CPU (arm64)" menu, resolves dependency and `select` relationships, and then drives the Makefile object selection based on the user's final configuration.

## Dependencies
All options depend on kernel-mode SIMD support on arm64. Several entries also depend indirectly on shared crypto library helpers such as `CRYPTO_LIB_AES`, `CRYPTO_LIB_SHA256`, `CRYPTO_LIB_GF128MUL`, or `CRYPTO_LIB_AES_CBC_MACS`.

## Integration points
The file integrates with the arm64 crypto Makefile, the kernel crypto API registration paths in the implementation files, and CPU feature-specific runtime dispatch.

## Risks
Mis-specified `select` relationships could yield link-time failures or missing helper code. The file also encodes overlap between implementations, so priority and coexistence behavior depend on the implementation files staying aligned with the configuration model.

## Test/build signals
Signals include Kconfig visibility under the right CPU/SIMD prerequisites, successful object selection in the crypto Makefile, and runtime presence of the advertised algorithms in the kernel crypto API.
