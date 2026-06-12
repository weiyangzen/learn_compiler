# Research: sources/linux/fs/crypto/keysetup_v1.c

## Purpose
This file contains compatibility key setup for deprecated fscrypt v1 policies. It supports the legacy AES-128-ECB nonce KDF, process-subscribed keyring lookup, and v1 DIRECT_KEY mode through a global table of shared direct keys.

## Important APIs/Data Structures
- `find_and_lock_process_key()` searches current task subscribed keyrings for legacy `logon` keys by prefix and descriptor, validates the payload, and returns it with the key semaphore held for read.
- `struct fscrypt_direct_key` records a prepared direct key keyed by superblock, descriptor, mode, and raw key bytes.
- `fscrypt_put_direct_key()` drops a direct-key reference and removes it from the global hash table on last use.
- `fscrypt_setup_v1_file_key()` dispatches between DIRECT_KEY and derived-key setup.
- `fscrypt_setup_v1_file_key_via_subscribed_keyrings()` implements the process-keyring fallback used when no filesystem-level key exists.

## Control Flow
For non-DIRECT_KEY v1 policies, `setup_v1_file_key_derived()` uses the inode nonce as an AES-128 encryption key and encrypts blocks of the raw master key to produce a per-file key. The derived key is prepared through `fscrypt_set_per_file_enc_key()` and then zeroed.

For DIRECT_KEY v1 policies, `setup_v1_file_key_direct()` gets or creates a shared `fscrypt_direct_key`. Lookup hashes by descriptor rather than raw key to avoid timing exposure through hash selection, then compares descriptor, mode, prepared state, and raw key with `crypto_memneq()`. A missing direct key is allocated, prepared using the master key directly, inserted under a spinlock, and assigned to the inode info.

The subscribed-keyring path searches the standard fscrypt key description prefix first, then an optional filesystem legacy prefix. It validates payload size and minimum key size before using the raw key bytes, then releases the key semaphore and key reference.

## Dependencies
The file depends on AES helpers, constant-time crypto comparison, Linux keyrings and `key_type_logon`, hashtable and spinlock APIs, fscrypt prepared-key helpers, and v1 policy descriptor fields. It relies on the caller to have already selected encryption mode and checked master key size where applicable.

## Integration Points
`keysetup.c` calls `fscrypt_setup_v1_file_key()` for filesystem-level v1 master keys and calls `fscrypt_setup_v1_file_key_via_subscribed_keyrings()` as a legacy fallback after filesystem keyring lookup misses. Teardown in `keysetup.c` calls `fscrypt_put_direct_key()` when `ci_direct_key` is set.

## Risks
The legacy KDF is explicitly weaker than HKDF because derived keys can be reversed to recover the master key if one derived key is compromised. DIRECT_KEY stores raw key bytes in `fscrypt_direct_key` for comparison and must be wiped on free. Process-subscribed keyrings have visibility/removal limitations, which is why this remains a fallback only. Hashing by descriptor reduces timing leakage, but descriptor collisions and concurrent insertion still require exact comparisons and refcounting.

## Test/Build Signals
Build signals include AES helper availability, keyring support, and v1 fscrypt UAPI definitions. Runtime tests should cover legacy key lookup by standard and filesystem prefixes, invalid payload rejection, too-short key rejection, v1 derived-key decryption compatibility, DIRECT_KEY sharing and refcount teardown, and fallback ordering that prefers filesystem-level keys over process-subscribed keys.
