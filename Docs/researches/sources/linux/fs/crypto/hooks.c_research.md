# Research: sources/linux/fs/crypto/hooks.c

## Purpose
This file implements fscrypt hooks used by higher-level filesystem operations. It gates opens, links, renames, lookups, readdir, setattr, flag changes, symlink creation/encryption/decryption, and symlink stat size reporting so encrypted directories and files obey fscrypt key and policy rules.

## Important APIs/Data Structures
- `fscrypt_file_open()` requires the file key and verifies parent/child policy compatibility.
- `__fscrypt_prepare_link()` and `__fscrypt_prepare_rename()` reject no-key dentries and cross-policy operations.
- `__fscrypt_prepare_lookup()` and `fscrypt_prepare_lookup_partial()` prepare no-key dentry state for encrypted directory lookup.
- `fscrypt_prepare_setflags()` derives the secret dirhash key when enabling casefolding on an encrypted directory.
- `fscrypt_prepare_symlink()`, `__fscrypt_encrypt_symlink()`, `fscrypt_get_symlink()`, and `fscrypt_symlink_getattr()` implement encrypted symlink sizing, storage, retrieval, caching, and visible `st_size`.
- `struct fscrypt_symlink_data` from the private header stores the encrypted symlink ciphertext length followed by ciphertext.

## Control Flow
File open first calls `fscrypt_require_key()`, then uses a cheap RCU parent check to avoid expensive parent ref acquisition for unencrypted parents. If the parent may be encrypted, it takes the parent dentry reference and calls `fscrypt_has_permitted_context()`.

Link and rename preparation reject no-key names and enforce that files entering encrypted directories have permitted encryption context. Lookup preparation calls filename setup, marks the dentry as no-key when needed, and allows `-ENOENT` to represent lookup misses.

Symlink creation is two-phase. `fscrypt_prepare_symlink()` computes the on-disk length from the inherited policy and returns either the plaintext target for unencrypted directories or a NULL name requiring later encryption. `__fscrypt_encrypt_symlink()` writes the ciphertext length prefix, encrypts the target with filename encryption, NUL-fills the trailing byte, and caches the plaintext in `inode->i_link`. `fscrypt_get_symlink()` returns the cached plaintext when available; otherwise it loads the encrypted target, sets up encryption info, decrypts or no-key-encodes the name, and caches only key-backed plaintext. `fscrypt_symlink_getattr()` obtains the same user-visible target and reports its length.

## Dependencies
The file depends on fscrypt policy/key helpers, filename encryption helpers, dentry no-key helpers, VFS dentry/inode/file structures, delayed calls, RCU, dentry parent references, memory allocation, and exported kernel symbols. It assumes filesystem callers invoke these hooks at the documented points before operations become visible or transactional.

## Integration Points
Filesystems call these functions from `open`, `link`, `rename`, `lookup`, `atomic_open`, `readdir`, `setattr`, `setflags`, symlink creation, symlink `get_link`, and symlink getattr paths. The file integrates with `policy.c` for context permission checks and inherited policies, `keysetup.c` for key availability, and filename crypto for symlink target encryption/decryption.

## Risks
The main correctness risk is allowing an operation that mixes incompatible encryption policies inside an encrypted tree. Symlink handling has length and corruption risks because the stored format includes a historical ciphertext-length prefix and an extra byte. No-key names must be rejected for link/rename so encrypted names are not manipulated without the directory key. `i_link` caching uses release/cmpxchg ordering; caching no-key encoded targets would become stale after a key is added, so the code avoids it.

## Test/Build Signals
Useful signals include open failures on missing keys, successful access with keys, rejection of links/renames across incompatible encrypted directories, lookup and delete behavior without keys, casefold enablement on v2 encrypted directories, encrypted symlink length limits, symlink readlink/lstat consistency, corrupt symlink prefix handling with `-EUCLEAN`, and exported symbol availability for filesystem modules.
