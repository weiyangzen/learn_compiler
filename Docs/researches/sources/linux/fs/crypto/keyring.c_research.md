# Research: sources/linux/fs/crypto/keyring.c

## Purpose
This file implements the filesystem-level fscrypt master-key keyring and the ioctls for adding, removing, and querying encryption keys. It tracks master key presence, per-user claims for v2 keys, incompletely removed keys with still-live decrypted inodes, provisioning keys, and test dummy encryption keys.

## Important APIs/Data Structures
- `struct fscrypt_keyring` stores a spinlock-protected hash table of `fscrypt_master_key` objects for a superblock.
- `fscrypt_find_master_key()`, `fscrypt_put_master_key()`, and `fscrypt_put_master_key_activeref()` implement lookup and two-level lifetime management.
- `fscrypt_ioctl_add_key()`, `fscrypt_ioctl_remove_key()`, `fscrypt_ioctl_remove_key_all_users()`, and `fscrypt_ioctl_get_key_status()` are the exported ioctl implementations.
- `key_type_fscrypt_user` represents a user's claim on a v2 master key inside `mk_users`.
- `key_type_fscrypt_provisioning` allows master key material to be passed indirectly through Linux keyrings.
- `fscrypt_add_test_dummy_key()` and `fscrypt_get_test_dummy_key_identifier()` support the `test_dummy_encryption` mount option.

## Control Flow
Adding a key validates the userspace key spec, reserved fields, privileges for descriptor-based v1 keys, key size, and hardware-wrapped flags. Key material is copied directly from userspace or retrieved from a provisioning key. For v2 identifiers, `add_master_key()` initializes HKDF, derives the key identifier, and zeroes the raw KDF input when possible. `do_add_master_key()` serializes lookup plus insertion, allocates `s_master_keys` if needed, creates a new `fscrypt_master_key`, or adds the current user to an existing key and re-presents an incompletely removed key.

Removing a key validates the spec and privileges, finds the key, removes the current user's claim or all claims, and only removes the master key itself when no claims remain. Removal clears `mk_present`, wipes the secret, drops the present active ref, then tries to sync, prune dentries, and evict decrypted inodes. If inodes remain, the key stays in the hash table as incompletely removed so later eviction, retry, or re-add can resolve it.

Status lookup reports absent, present, or incompletely removed. For v2 keys it also reports user count and whether the current user has added the key. Unmount destruction walks all key buckets, expects no live encrypted inodes, initiates removal of remaining present keys, and frees the filesystem keyring.

## Dependencies
The file depends on Linux keyrings, capabilities, usercopy, RCU hash traversal, refcounts, spinlocks, rwsems, sync and dcache eviction helpers, inode state, fscrypt HKDF/keysetup helpers, blk-crypto hardware-wrapped secret derivation, and superblock encryption state. It relies on `fscrypt_master_key` fields defined in `fscrypt_private.h`.

## Integration Points
Policy setup calls `fscrypt_verify_key_added()` before allowing v2 encryption policies. Key setup calls `fscrypt_find_master_key()` to unlock inodes and links decrypted inodes to `mk_decrypted_inodes`. Inode eviction calls `fscrypt_put_master_key_activeref()` through keysetup teardown. Mount dummy encryption calls add the per-boot dummy key on demand. Initialization registers both custom key types through `fscrypt_init_keyring()`.

## Risks
The lifecycle has multiple races: lookup can happen while a key is being removed; inodes can remain busy after removal; users can share v2 keys; and old key structs can become absent while another add races. The code mitigates this with separate active and structural refs, `mk_sem`, RCU hash removal, and a global add mutex. Secret zeroization must happen when keys transition away from present. Removal status is informational, so callers must inspect status flags to know whether files remain busy or other users still hold claims.

## Test/Build Signals
Build signals include keyring support, capability checks, provisioning key type registration, and fscrypt ioctl exports. Runtime tests should cover raw and hardware-wrapped add paths, key identifier return, v1 descriptor privilege checks, repeated adds by same/different users, remove with other users present, remove-all privilege checks, incompletely removed keys with open files, re-adding incompletely removed keys, status transitions, dummy key behavior, and unmount cleanup.
