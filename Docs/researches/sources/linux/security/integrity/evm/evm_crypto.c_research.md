# Research: sources/linux/security/integrity/evm/evm_crypto.c

## Purpose
This file calculates EVM HMACs and hashes over protected security xattrs plus inode metadata, manages the symmetric HMAC key, and updates or initializes `security.evm` xattrs.

## Important APIs/data structures
- `evm_set_key()` initializes the in-kernel HMAC key and sets `EVM_INIT_HMAC`.
- `evm_calc_hmac()` and `evm_calc_hash()` compute EVM digest material for HMACs and signatures.
- `evm_update_evmxattr()` recalculates and writes/removes `security.evm`.
- `evm_init_hmac()` computes initial HMAC values during inode security initialization.
- `evm_init_key()` obtains the encrypted key named `evm-key` and burns decrypted key material after use.
- Static `hmac_tfm` and `evm_tfm[]` cache crypto transforms.

## Control flow
Digest setup selects `hmac(sha1)` for HMAC xattrs or a requested hash algorithm for signatures. `evm_calc_hmac_or_hash()` iterates the configured xattr list, using a requested xattr value when supplied and reading others from VFS, then appends inode metadata through `hmac_add_misc()`. Portable signatures require `security.ima` to be present. Update logic refuses to transform immutable portable signatures, calculates a fresh HMAC, and writes `security.evm` or removes it when no protected xattrs remain.

## Dependencies
The file depends on Linux crypto shash APIs, VFS xattr helpers, encrypted keys, keyrings, inode metadata, init user namespace UID/GID encoding, and the EVM protected xattr list from `evm_main.c`.

## Integration points
EVM LSM hooks call `evm_update_evmxattr()` after xattr/metadata changes and call `evm_init_hmac()` during `inode_init_security`. Verification code in `evm_main.c` calls `evm_calc_hmac()` and `evm_calc_hash()`.

## Risks
HMAC format depends on enabled xattrs, UID/GID namespace encoding, inode generation, and optional filesystem UUID; changing these breaks existing labels. Unsupported xattrs or non-init user namespaces return `-EOPNOTSUPP`. `evm_set_key()` is one-shot guarded by a busy bit and does not clear that bit on success, preventing later changes.

## Test/build signals
Build requires crypto hash/HMAC and encrypted key support. Runtime signals include "key initialized", transform allocation errors, and successful `security.evm` updates. Relabeling tests should cover HMAC validation, portable signature immutability, and filesystems with unsupported HMAC flags.
