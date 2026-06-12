# Research: sources/linux/drivers/crypto/aspeed/Kconfig

## Purpose
Defines the configuration menu for Aspeed crypto support, including the common HACE engine, optional hash and symmetric-crypto subfeatures, optional debug logging, and the separate ACRY RSA engine.

## Important APIs/Data Structures
- `config CRYPTO_DEV_ASPEED`: top-level enable for the Aspeed cryptographic engine family.
- `config CRYPTO_DEV_ASPEED_HACE_HASH`: enables HACE hash support and selects SHA/HMAC dependencies.
- `config CRYPTO_DEV_ASPEED_HACE_CRYPTO`: enables HACE symmetric crypto support and selects AES/DES plus ECB/CBC/CTR.
- `config CRYPTO_DEV_ASPEED_ACRY`: enables the RSA engine and selects `CRYPTO_RSA`.
- `config CRYPTO_DEV_ASPEED_DEBUG`: turns on debug messaging.

## Control Flow
Kconfig determines which Aspeed subdrivers are even compiled and what helper algorithms are selected into the kernel. The top-level symbol gates all Aspeed crypto objects; subfeature symbols decide whether hash, symmetric crypto, or RSA support gets linked and exposed at runtime.

## Dependencies
The main symbol depends on `ARCH_ASPEED || COMPILE_TEST`, while subfeatures depend on the main driver symbol. The file also uses `select` extensively to guarantee that the Crypto API building blocks required by each subfeature are present.

## Integration Points
- Drives the Aspeed Makefile's object selection for `aspeed-hace-hash.o`, `aspeed-hace-crypto.o`, and `aspeed-acry.o`.
- Must stay aligned with source-file feature guards and user-visible help text, especially the described debug behavior and supported algorithms.

## Risks
Because the top-level symbol covers multiple subengines, stale or inaccurate help text can overstate what a given configuration actually builds. `select` use is convenient but can mask dependency complexity, so future source changes need a corresponding Kconfig review.

## Test/Build Signals
This file is a primary build signal: enabling or disabling subfeatures should deterministically add or remove the matching objects and runtime registrations. `COMPILE_TEST` support also makes it useful for cross-architecture build coverage even without Aspeed hardware.
