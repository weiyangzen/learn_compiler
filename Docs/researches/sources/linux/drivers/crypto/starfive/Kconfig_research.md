# Research: sources/linux/drivers/crypto/starfive/Kconfig

## Purpose
This Kconfig file introduces the build-time option for StarFive JH7110 cryptographic acceleration. It defines the user-visible kernel configuration symbol, its platform dependencies, the crypto subsystems it selects, and the high-level feature scope exposed by the StarFive driver stack.

## Important APIs and Data Structures
- `config CRYPTO_DEV_JH7110`: main tristate option controlling whether the StarFive crypto module is built in or as `jh7110-crypto`.
- `depends on (SOC_STARFIVE && AMBA_PL08X) || COMPILE_TEST`: expresses that the hardware driver requires the StarFive SoC family and AMBA PL08X DMA in production, but may still be compile-tested elsewhere.
- `depends on HAS_DMA`: the driver fundamentally relies on DMA support.
- `select` lines: pull in `CRYPTO_ENGINE`, HMAC/SHA/SM3/RSA/AES primitives, and AEAD/block modes (`CCM`, `GCM`, `ECB`, `CBC`, `CTR`) needed by the implementation.

## Control Flow
At configuration time, enabling `CRYPTO_DEV_JH7110` causes Kbuild to include the StarFive driver objects from the companion Makefile and ensures prerequisite crypto subsystems are selected. The file does not contain runtime logic, but it determines whether probe/registration code in `jh7110-cryp.c`, `jh7110-aes.c`, and sibling files is compiled and linked.

## Dependencies
- Kconfig symbols `SOC_STARFIVE`, `AMBA_PL08X`, `COMPILE_TEST`, and `HAS_DMA`.
- Linux crypto subsystem Kconfig entries selected here.
- Companion `Makefile` and source files under `drivers/crypto/starfive/`.

## Integration Points
- This option is the only visible menu entry for the StarFive crypto block in this directory slice.
- The help text states the module covers public-key algorithms, skciphers, AEAD, and hash functions, matching the split object list in the Makefile.
- `select CRYPTO_ENGINE` aligns with the implementation’s use of the crypto engine registration APIs.

## Risks
- `select` can force-enable a broad set of crypto features, so mis-scoping here would silently alter kernel configuration beyond the StarFive driver itself.
- The hard dependency on `AMBA_PL08X` ties the driver to a specific DMA infrastructure assumption; if hardware support broadens, this Kconfig may become too restrictive.
- The help text promises RSA, skcipher, AEAD, and hash coverage. If source files diverge from that set, config-time expectations will become inaccurate.

## Test and Build Signals
- Build signal: the symbol is tristate and explicitly names the loadable module `jh7110-crypto`.
- Compatibility signal: `COMPILE_TEST` support means the code should at least build on non-StarFive platforms.
- Dependency signal: the file makes DMA availability and crypto-engine infrastructure mandatory for a successful build.
