# Research: sources/linux/crypto/krb5/Kconfig

## Purpose
- Declares the Kconfig knobs for enabling the Kerberos 5 crypto library and its optional self-tests.
- It documents the intended scope of the feature as a library for network filesystems rather than a generic user-facing crypto primitive bundle.

## Important APIs/Data Structures
- Defines `CONFIG_CRYPTO_KRB5` as a tristate selecting the crypto manager plus the exact primitive families the implementation needs: authenc, HMAC/CMAC, SHA1/SHA256/SHA512, CBC/CTS, AES, and Camellia.
- Defines `CONFIG_CRYPTO_KRB5_SELFTESTS` as a boolean gated by `CRYPTO_KRB5`, enabling module-load or boot-time self-testing in the implementation.

## Control Flow
- There is no runtime logic; the file controls build-time inclusion and dependency propagation.
- Selecting `CRYPTO_KRB5` causes the Makefile object list and surrounding crypto subsystem to pull in the Kerberos sources plus all required algorithm providers, while `CRYPTO_KRB5_SELFTESTS` controls whether the internal selftest code is compiled and invoked.

## Dependencies
- Depends entirely on the Kconfig system and on the named crypto symbols existing in the tree.
- The selected primitives mirror the implementation in `krb5_api.c`, `rfc3961_simplified.c`, `rfc6803_camellia.c`, and `rfc8009_aes2.c`, so changing the code without revisiting the selections risks missing runtime dependencies.

## Integration Points
- Integrates the Kerberos crypto library into the kernel configuration menu and ensures downstream consumers can enable it with one symbol.
- The explicit `select` list is also the build-time contract between the Kerberos profile code and the lower-level crypto providers it instantiates by name at runtime.

## Risks
- Overly narrow or stale `select` lines would let the module build but fail at runtime with `-ENOPKG` when `crypto_alloc_*()` tries to instantiate missing primitives.
- Because `select` forces dependencies on, policy changes in the Kerberos code can silently broaden kernel crypto footprint unless this file is reviewed alongside implementation changes.

## Test/Build Signals
- The main signal is that enabling `CONFIG_CRYPTO_KRB5` leads to a successful build of `krb5.o` with all required lower-level crypto modules available.
- If `CONFIG_CRYPTO_KRB5_SELFTESTS` is enabled, later module init behavior in `krb5_api.c` provides the runtime validation path.
