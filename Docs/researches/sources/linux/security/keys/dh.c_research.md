# Research: sources/linux/security/keys/dh.c
## Purpose
This file implements keyctl Diffie-Hellman public/shared-secret computation and optional SP800-108 counter-mode KDF output using key payloads stored in the kernel key service.

## Important APIs/Data Structures
- `keyctl_dh_compute()` is the native syscall helper.
- `__keyctl_dh_compute()` contains the shared implementation used by native and compat paths.
- `dh_data_from_key()` reads and duplicates user-key payloads for prime, base, and private values.
- `keyctl_dh_compute_kdf()` runs `crypto_kdf108_ctr_generate()` and copies requested KDF output to userspace.

## Control Flow
The implementation validates user pointers and optional KDF limits, allocates a hash transform when KDF is requested, reads DH parameters from user keys, encodes a DH secret for the crypto KPP API, allocates the `dh` transform, computes the public/shared result, then either returns/copies raw DH output or concatenates `otherinfo` and runs the KDF. All sensitive buffers are freed on exit.

## Dependencies
The file depends on key lookup/read permissions, user key payloads, user-copy helpers, Linux crypto KPP DH, crypto hash API, SP800-108 KDF, scatterlists, and sensitive memory clearing.

## Integration Points
Native keyctl dispatch calls `keyctl_dh_compute()`, and compat code calls `__keyctl_dh_compute()`. Kconfig gates the file through `CONFIG_KEY_DH_OPERATIONS`.

## Risks
Inputs are security-sensitive and sourced from keys plus userspace pointers. Permission checks are limited to readable `user` keys. Buffer length handling differs between raw DH and KDF modes; raw mode supports buflen zero as size query, while KDF mode enforces maximum output/otherinfo sizes. Sensitive values must be cleared on every error path.

## Test/Build Signals
Signals include successful DH output from valid keys, `-ENOKEY`/`-EOPNOTSUPP` for missing or wrong key types, raw output size query, `-EOVERFLOW` for short raw buffers, KDF output length limits, nonzero spare rejection, and fault injection for allocation/copy failures.
