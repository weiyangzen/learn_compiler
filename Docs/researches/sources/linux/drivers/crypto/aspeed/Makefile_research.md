# Research: sources/linux/drivers/crypto/aspeed/Makefile

## Purpose
Defines how the Aspeed crypto drivers are assembled from the common HACE core plus optional hash, optional symmetric-crypto, and optional ACRY RSA objects.

## Important APIs/Data Structures
- `hace-hash-$(CONFIG_CRYPTO_DEV_ASPEED_HACE_HASH) := aspeed-hace-hash.o`
- `hace-crypto-$(CONFIG_CRYPTO_DEV_ASPEED_HACE_CRYPTO) := aspeed-hace-crypto.o`
- `obj-$(CONFIG_CRYPTO_DEV_ASPEED) += aspeed_crypto.o`
- `aspeed_crypto-objs := aspeed-hace.o $(hace-hash-y) $(hace-crypto-y)`
- `aspeed_acry-$(CONFIG_CRYPTO_DEV_ASPEED_ACRY) += aspeed-acry.o`
- `obj-$(CONFIG_CRYPTO_DEV_ASPEED) += $(aspeed_acry-y)`

## Control Flow
The Makefile first builds the common `aspeed_crypto` aggregate from the HACE core plus optional hash/crypto subobjects, then separately appends the ACRY RSA object when requested. Runtime consequences follow directly from this layout: HACE subfeatures are grouped under the top-level Aspeed symbol, while ACRY is independently optional but still keyed off the same top-level driver enable.

## Dependencies
Depends on the Kconfig symbols defined in `drivers/crypto/aspeed/Kconfig` and on standard Kbuild object-list expansion rules.

## Integration Points
- Couples directly to the source files whose reports already exist or are requested elsewhere.
- Mirrors the Kconfig split between common HACE support, optional HACE hash/crypto features, and optional ACRY support.

## Risks
Object grouping is slightly nontrivial because `obj-$(CONFIG_CRYPTO_DEV_ASPEED)` is used twice: once for the HACE aggregate and once for the optional ACRY object. Future maintainers need to keep that pattern in mind when adding new subfeatures to avoid accidental unconditional linkage.

## Test/Build Signals
The file itself is a build matrix definition. Good validation includes building with only the top-level symbol, with each HACE subfeature independently, and with ACRY enabled, ensuring the expected object set is linked and the corresponding runtime registrations appear.
