# Research: sources/linux/security/integrity/digsig.c

## Purpose
This file manages integrity keyrings and dispatches IMA/EVM/module-style signature verification to the correct legacy, asymmetric, or modsig verifier.

## Important APIs/data structures
- Static `keyring[INTEGRITY_KEYRING_MAX]` caches `.evm`, `.ima`, `.platform`, and `.machine` keyring pointers.
- `integrity_digsig_verify()` verifies xattr signatures by xattr signature type.
- `integrity_modsig_verify()` verifies appended module-style signatures.
- `integrity_init_keyring()` creates integrity keyrings with optional restrictions.
- `integrity_load_x509()` and `integrity_load_cert()` load certificates into a selected integrity keyring.

## Control flow
Verification first resolves a keyring by id, then switches on `sig[1]`: type 1 uses the older `digsig_verify()` ABI without the xattr type byte, type 2 uses asymmetric file digest signatures, and type 3 uses v3 file-id signatures. Initialization chooses permissions and restrictions based on keyring id and configuration, allocates the keyring, registers platform/machine trusted keys, and loads a module certificate into `.ima` when applicable.

## Dependencies
The file depends on Linux keyrings, `key_type_keyring`, asymmetric certificate loading, `kernel_read_file_from_path()`, `keys/system_keyring.h`, and integrity declarations. Restrictions depend on trusted keyring configuration and CA checks.

## Integration points
IMA appraisal and EVM verification call `integrity_digsig_verify()`. IMA modsig support calls `integrity_modsig_verify()`. Init paths in IMA/EVM call `integrity_init_keyring()` and optional X.509 loaders.

## Risks
Keyring id bounds are enforced, but missing keyrings cause verification failures. Trust restriction choices are configuration-sensitive; disabling trusted keyrings changes whether userspace may add keys. Machine keyring permissions intentionally become read-only after boot loading.

## Test/build signals
Build requires `CONFIG_INTEGRITY_SIGNATURE` and optionally `CONFIG_INTEGRITY_ASYMMETRIC_KEYS`. Runtime signals include keyring allocation logs, successful X.509 load notices, and signature verification return codes such as `-ENOKEY`, `-EOPNOTSUPP`, or crypto verification errors.
