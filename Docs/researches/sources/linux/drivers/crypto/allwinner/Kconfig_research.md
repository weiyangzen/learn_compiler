# Research: sources/linux/drivers/crypto/allwinner/Kconfig

## Purpose
Defines Kconfig options for Allwinner hardware crypto blocks, including the legacy Security System (`sun4i-ss`) and the Crypto Engine (`sun8i-ce`) covered by this subset.

## Important APIs/Data Structures
- `CRYPTO_DEV_ALLWINNER`: top-level boolean gate for Allwinner crypto offload support.
- `CRYPTO_DEV_SUN4I_SS`, `CRYPTO_DEV_SUN4I_SS_PRNG`, `CRYPTO_DEV_SUN4I_SS_DEBUG`
- `CRYPTO_DEV_SUN8I_CE`, `CRYPTO_DEV_SUN8I_CE_DEBUG`, `CRYPTO_DEV_SUN8I_CE_HASH`, `CRYPTO_DEV_SUN8I_CE_PRNG`, `CRYPTO_DEV_SUN8I_CE_TRNG`
- Additional `CRYPTO_DEV_SUN8I_SS*` symbols for a separate engine family.

## Control Flow
Configuration time only. The top-level symbol exposes vendor support on `ARCH_SUNXI` or `COMPILE_TEST`; child symbols then pull in algorithm framework dependencies like `CRYPTO_SKCIPHER`, `CRYPTO_ENGINE`, `CRYPTO_RNG`, `CRYPTO_MD5`, or `DEBUG_FS`.

## Dependencies
Depends on architecture, PM support, and the crypto framework Kconfig symbols selected by each engine.

## Integration Points
Feeds directly into `drivers/crypto/allwinner/Makefile` and the `sun4i-ss` / `sun8i-ce` sub-Makefiles. Debug and optional PRNG/hash/TRNG files in this subset are controlled here.

## Risks
Because helper features such as debug stats or PRNG support are separate booleans, mismatched configs can build only partial functionality. The help text also documents supported SoCs, so stale descriptions could mislead users even if the code still builds.

## Test/Build Signals
Configuration and build output are the main signals. Enabling `CRYPTO_DEV_SUN4I_SS` should compile the aggregated `sun4i-ss` object, and enabling `CRYPTO_DEV_SUN8I_CE` should pull in `sun8i-ce`, with optional extra objects controlled by the subordinate booleans.
