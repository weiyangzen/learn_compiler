# Research: sources/linux/crypto/Kconfig

## Purpose
This Kconfig file is the configuration entry point for the Linux crypto subsystem. It defines the top-level `CRYPTO` menu, the core API feature toggles, algorithm family enablement, userspace AF_ALG options, self-test controls, and architecture-specific crypto menu inclusion.

## Important APIs / Data Structures
- `menuconfig CRYPTO` is the root switch that enables the kernel cryptographic API.
- Core layering symbols such as `CRYPTO_ALGAPI`, `CRYPTO_AEAD`, `CRYPTO_HASH`, `CRYPTO_AKCIPHER`, `CRYPTO_KPP`, and `CRYPTO_ACOMP` express the type system used by the implementation files in this directory.
- Policy and safety symbols include `CRYPTO_FIPS`, `CRYPTO_SELFTESTS`, and `CRYPTO_SELFTESTS_FULL`.
- Userspace exposure is controlled by `CRYPTO_USER`, `CRYPTO_USER_API`, `CRYPTO_USER_API_HASH`, `CRYPTO_USER_API_SKCIPHER`, `CRYPTO_USER_API_RNG`, `CRYPTO_USER_API_AEAD`, and `CRYPTO_USER_API_ENABLE_OBSOLETE`.
- Algorithm-specific toggles relevant to the listed sources include `CRYPTO_ADIANTUM`, `CRYPTO_AEGIS128`, `CRYPTO_AEGIS128_SIMD`, and `CRYPTO_AES`.

## Control Flow
- Entering `if CRYPTO` gates the entire subtree, so all downstream menus and symbols depend on the root crypto API being enabled.
- Core/helper options are declared first so later algorithm families can `select` the required type support.
- Public-key, block cipher, length-preserving mode, AEAD, hash, compression, RNG, and userspace interface menus are grouped by capability rather than by file.
- Self-test and FIPS options influence runtime behavior indirectly by enabling the manager and test infrastructure used by `algapi.c` and `algboss.c`.
- The tail of the file conditionally includes architecture crypto Kconfigs and then external crypto-related Kconfigs from `drivers/crypto/`, `crypto/asymmetric_keys/`, `certs/`, and `crypto/krb5/`.

## Dependencies
- Depends on general Kconfig infrastructure and kernel symbols such as `NET`, `EXPERT`, `SMP`, `MODULE_SIG`, and architecture selectors.
- Ties directly to build rules in `sources/linux/crypto/Makefile`, where `CONFIG_*` symbols decide which objects are compiled.
- Feeds runtime code paths in files such as `af_alg.c`, `algif_*`, `algapi.c`, `aes.c`, `adiantum.c`, and `aegis128-core.c`.

## Integration Points
- `CRYPTO_MANAGER2` selects type backends during self-test-enabled builds, matching the runtime template/test manager in `algboss.c`.
- `CRYPTO_USER_API*` symbols enable the AF_ALG transport and protocol adapters implemented by `af_alg.c` and `algif_*`.
- `CRYPTO_AEGIS128_SIMD` drives the optional SIMD registration path compiled from `aegis128-neon.c` and `aegis128-neon-inner.c`.
- `CRYPTO_ADIANTUM`, `CRYPTO_AES`, and similar feature symbols map directly to object inclusion in the Makefile.

## Risks
- Mis-specified `select` chains can force in dependencies the caller did not expect, especially around self-tests and userspace APIs.
- `CRYPTO_FIPS` depends on both DRBG and self-tests; enabling it without understanding the boot/runtime implications can trigger stricter failure behavior.
- Userspace API enablement exposes algorithm access through sockets, so configuration mistakes can widen attack surface.
- Architecture-specific crypto menus are intentionally skipped under `KMSAN` to avoid assembly false positives; missing that context can confuse build debugging.

## Test / Build Signals
- `CRYPTO_SELFTESTS` and `CRYPTO_SELFTESTS_FULL` are the strongest runtime validation signals declared here.
- `CRYPTO_USER_API_*` toggles are build signals for `af_alg.o` and `algif_*.o`.
- `CRYPTO_AEGIS128_SIMD` is a build signal for optional SIMD support and depends on architecture support through the included arch crypto Kconfigs.
- The presence of `CRYPTO_MANAGER` and `CRYPTO_MANAGER2` indicates that template instantiation and algorithm registration tests are expected in the resulting build.
