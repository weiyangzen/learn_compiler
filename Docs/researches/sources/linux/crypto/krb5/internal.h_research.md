# Research: sources/linux/crypto/krb5/internal.h

## Purpose
- Defines the internal interface and profile abstraction used by the Kerberos 5 crypto library implementation.
- It centralizes the per-enctype operation table, size/alignment helpers, test-vector structure declarations, and cross-file function prototypes.

## Important APIs/Data Structures
- The most important structure is `struct krb5_crypto_profile`, whose function pointers define PRF, key derivation, key packaging, encrypt/decrypt, and MIC generation/verification behavior for each enctype family.
- Other notable interfaces are the `krb5_aead_*` / `krb5_shash_*` sizing macros, the selftest record structures, the extern declarations for supported enctypes, and the prototypes for API/KDF/profile helper functions across the subtree.

## Control Flow
- The header itself has no runtime body, but it defines the dispatch model used everywhere else: public API calls in `krb5_api.c` eventually invoke methods from the selected `krb5_crypto_profile`.
- It also chooses whether `krb5_selftest()` is a real function or an inline stub based on `CONFIG_CRYPTO_KRB5_SELFTESTS`, which changes module-init behavior without touching the caller.

## Dependencies
- Depends on the public `crypto/krb5.h` types, scatterlists, shash, and skcipher interfaces.
- Every implementation file in this subtree depends on these declarations staying in lockstep, especially the profile method signatures and enctype externs.

## Integration Points
- Acts as the private ABI for the KRB5 subtree, letting API, KDF, and RFC-specific files compile separately while sharing one dispatch and sizing model.
- It also bridges optional selftest code into the normal module init path without forcing the rest of the code to include selftest-specific headers directly.

## Risks
- Because the profile abstraction is central, signature drift or inconsistent field semantics here would break multiple enctypes at once.
- The convenience sizing macros encode alignment policy for embedded AEAD/shash requests; if they stop matching actual crypto object requirements, request-buffer calculations elsewhere will become invalid.

## Test/Build Signals
- Successful compilation/linkage of the whole `crypto/krb5` subtree is the primary signal that the declarations remain coherent.
- Runtime confidence comes from the public API calling into the right profile methods and, when enabled, selftests validating those implementations.
