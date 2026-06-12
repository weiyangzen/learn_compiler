# Research: sources/linux/crypto/krb5/Makefile

## Purpose
- Defines the object composition for the Kerberos 5 crypto module.
- It is the build manifest that ties the Kconfig symbols to the source files implementing the API, KDF, profiles, and optional selftests.

## Important APIs/Data Structures
- Lists the core objects for `krb5.o`: `krb5_kdf.o`, `krb5_api.o`, `rfc3961_simplified.o`, `rfc3962_aes.o`, `rfc6803_camellia.o`, and `rfc8009_aes2.o`.
- Conditionally appends `selftest.o` and `selftest_data.o` when `CONFIG_CRYPTO_KRB5_SELFTESTS` is enabled, and binds the final aggregate object to `obj-$(CONFIG_CRYPTO_KRB5)`.

## Control Flow
- There is no runtime control flow; the file controls which compilation units are linked into the single `krb5.o` module.
- The conditional object list is the build-time branch that determines whether `krb5_selftest()` resolves to a real implementation or only to the inline stub declared in `internal.h`.

## Dependencies
- Depends on the Kbuild system and the symbol names defined in `Kconfig`.
- The listed files map directly to the declared Kerberos profiles and API surface, so any new enctype/profile implementation must be added here or it will never be linked into the module.

## Integration Points
- It is the build integration point turning the Kerberos sources into one logical crypto module.
- The object layout also reflects the code architecture: shared KDF/API code plus per-RFC enctype descriptions and optional selftest sources.

## Risks
- A stale object list would produce link failures or, worse, a build that succeeds but omits a profile referenced from `krb5_api.c`'s supported-enctype table.
- Because the file aggregates into one module, symbol visibility and init ordering inside that module depend on all listed objects remaining consistent.

## Test/Build Signals
- The direct signal is successful Kbuild linkage of `krb5.o` with or without selftests enabled.
- There are no runtime hooks here; later module init and selftest execution validate that the chosen object set is coherent.
