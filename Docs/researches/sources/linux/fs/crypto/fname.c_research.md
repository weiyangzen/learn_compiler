# Research: sources/linux/fs/crypto/fname.c

## Purpose
This file implements fscrypt filename encryption, decryption, no-key filename presentation, lookup-name preparation, encrypted-name matching, SipHash directory hashing, and dentry revalidation for encrypted directories.

## Important APIs/Data Structures
- `struct fscrypt_nokey_name` encodes dirhash, a ciphertext prefix, and optional SHA-256 suffix hash for keyless directory entries.
- `FSCRYPT_FNAME_MIN_MSG_LEN` enforces a minimum encrypted filename block size.
- `fscrypt_fname_encrypt()` and `fname_decrypt()` perform skcipher operations for filename bytes.
- `fscrypt_setup_filename()` prepares `struct fscrypt_name` for lookup/create/delete paths.
- `fscrypt_match_name()` handles direct ciphertext matching or long no-key-name hash matching.

## Control Flow
Filename encryption copies plaintext into the output buffer, NUL-pads to the encrypted length, generates IV index zero, and encrypts in place. Decryption reverses that and trims trailing NUL padding with `strnlen()`.

When presenting disk names to userspace, `fscrypt_fname_disk_to_usr()` returns dot/dotdot unchanged, rejects too-short ciphertext, decrypts if the key is available, or base64url-encodes a no-key structure. Long ciphertext names store the first 149 bytes plus SHA-256 of the remainder to stay within `NAME_MAX`.

`fscrypt_setup_filename()` returns plaintext names directly for unencrypted directories and dot entries. For encrypted directories with a key, it encrypts the user name to produce the disk name. Without a key, lookup-only callers may supply a base64 no-key name, which is decoded into hash fields and possibly a full ciphertext name; create paths fail with `-ENOKEY`.

## Dependencies
It depends on skcipher crypto, SHA-256, base64url helpers, SipHash, dentry/namei APIs, and fscrypt private key/policy structures.

## Integration Points
Encrypted filesystems call these helpers for directory lookup, create, unlink, readdir presentation, casefold/hash support, and dentry revalidation. `crypto.c` supplies IV generation and encryption keys.

## Risks
No-key names are ABI-visible and must remain unambiguous, legal as filenames, and under `NAME_MAX`. Long no-key lookup relies on SHA-256 collision resistance and dirhash fields supplied by filesystems. Dentries marked `DCACHE_NOKEY_NAME` must be invalidated when keys become available to avoid stale keyless names.

## Test/Build Signals
Tests should cover filename padding sizes, short invalid ciphertext, dot/dotdot bypass, key-available encryption/decryption, keyless readdir names, long-name SHA-256 matching, lookup without keys versus create without keys, SipHash dirhashes, and dentry revalidation after adding an encryption key.
