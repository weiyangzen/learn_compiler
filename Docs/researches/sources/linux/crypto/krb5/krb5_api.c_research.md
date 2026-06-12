# Research: sources/linux/crypto/krb5/krb5_api.c

## Purpose
- Implements the public Kerberos 5 crypto API exported to the rest of the kernel.
- It provides enctype lookup, buffer sizing helpers, keyed transform preparation, and the top-level wrappers for encrypt/decrypt and MIC operations.

## Important APIs/Data Structures
- The supported enctype table `krb5_supported_enctypes[]` is the registry for the module, and exported functions include `crypto_krb5_find_enctype()`, the sizing/check helpers, `crypto_krb5_prepare_encryption()`, `crypto_krb5_prepare_checksum()`, `crypto_krb5_encrypt()`, `crypto_krb5_decrypt()`, `crypto_krb5_get_mic()`, and `crypto_krb5_verify_mic()`.
- Internal helpers `krb5_prepare_encryption()` and `krb5_prepare_checksum()` allocate and key the underlying AEAD/shash transforms using algorithm names and sizes defined by the selected `struct krb5_enctype`.

## Control Flow
- Callers first choose an enctype through `crypto_krb5_find_enctype()`, then can ask the library how much space a secure blob needs, prepare keyed crypto handles by deriving per-usage keys through the profile, and finally dispatch encrypt/decrypt or MIC operations through profile-specific methods.
- Module init simply runs `krb5_selftest()`, so all later exports assume the optional self-test gate has already accepted the compiled implementation set.

## Dependencies
- Depends on the profile abstraction and enctype descriptors declared in `internal.h`, plus the lower-level crypto API allocators for AEAD and shash objects.
- Runtime success also depends on the Kconfig-selected primitive implementations existing under the exact algorithm names embedded in each enctype descriptor; missing transforms are mapped from `-ENOENT` to `-ENOPKG`.

## Integration Points
- This is the integration layer consumed by network filesystems or other in-kernel Kerberos users: they do not call the RFC-specific files directly, only these exports and the `krb5_enctype` descriptors.
- It also ties together the per-RFC profiles by keeping the public API generic while deferring all enctype-specific mechanics to the selected profile methods.

## Risks
- The file performs only light validation before deferring to profile code, so wrong enctype metadata or profile wiring will propagate into keyed transform allocation and message processing failures later in the flow.
- The algorithm-name strings are runtime dependencies rather than compile-time links; drift between descriptor names and available crypto providers causes `-ENOPKG` failures that look like configuration issues rather than code bugs.

## Test/Build Signals
- The main signal is successful module initialization via `krb5_selftest()` when selftests are enabled.
- Runtime confidence comes from consumers being able to derive keyed transforms and perform round-trip encryption/MIC operations through the exported API without allocation or integrity failures.
