# Research: sources/linux/fs/crypto/keysetup.c

## Purpose
This file sets up per-inode fscrypt encryption state. It defines supported encryption modes, prepares Crypto API or inline-crypto keys, derives v2 subkeys, finds master keys, publishes `fscrypt_inode_info`, and tears down inode encryption state on eviction.

## Important APIs/Data Structures
- `fscrypt_modes[]` maps UAPI mode numbers to cipher names, key sizes, security strength, IV sizes, and blk-crypto modes.
- `fscrypt_prepare_key()` prepares either a filesystem-layer skcipher transform or an inline blk-crypto key.
- `fscrypt_destroy_prepared_key()` frees both possible prepared-key representations.
- `fscrypt_set_per_file_enc_key()`, `setup_per_mode_enc_key()`, and `fscrypt_setup_v2_file_key()` derive and prepare actual file encryption keys.
- `fscrypt_derive_dirhash_key()` and `fscrypt_hash_inode_number()` derive auxiliary SipHash outputs.
- `fscrypt_get_encryption_info()`, `fscrypt_prepare_new_inode()`, `fscrypt_put_encryption_info()`, `fscrypt_free_inode()`, and `fscrypt_drop_inode()` are the main inode-facing lifecycle APIs.

## Control Flow
Mode selection uses inode type: regular files use the contents mode, directories and symlinks use the filenames mode, and other file types are rejected. Key preparation first chooses inline crypto when selected; otherwise it allocates a synchronous skcipher by mode cipher string, verifies IV size, forbids weak keys, sets the raw key, and publishes the transform with release semantics.

Existing inode setup reads the persistent fscrypt context through `s_cop->get_context()`, converts it to a policy, validates policy support, allocates `fscrypt_inode_info`, selects the mode, sets data-unit bits, then calls `setup_file_encryption_key()`. That function resolves the policy's master key spec, searches the filesystem keyring, adds the dummy key on demand, falls back to subscribed keyrings for legacy v1 policies, verifies key presence and size, selects inline crypto, and dispatches to v1 or v2 setup. A successful setup is published with `cmpxchg_release()` to handle concurrent racing setup attempts, then linked into the master key's decrypted inode list.

New inode preparation inherits a directory policy or dummy policy, filters out unencrypted special files, generates a nonce, and sets up encryption info before filesystem transactions persist the context. Teardown frees direct keys or owned per-file keys, removes the inode from the master key's decrypted list, drops the active key ref, wipes the inode info, and frees cached encrypted symlink targets after RCU grace.

## Dependencies
The file depends on Crypto API skcipher support, random nonce generation, fscrypt policy/keyring/v1/inline helpers, inode and superblock encryption callbacks, casefold state, kernel memory caches, refcounts, locks, and SipHash. It assumes filesystems call setup before encrypted data/name operations and teardown at inode eviction/free time.

## Integration Points
`hooks.c` uses `fscrypt_require_key()` and `fscrypt_get_encryption_info()` for operations. `policy.c` calls `fscrypt_prepare_new_inode()` and `fscrypt_context_for_new_inode()`/`fscrypt_set_context()` around new inode creation. `keyring.c` tracks inodes linked from this file and uses `fscrypt_drop_inode()` semantics during key removal. Inline crypto and v1 compatibility are selected through helper calls from this file.

## Risks
Key setup is security-critical and race-prone. Incorrect mode selection, key-size validation, or HKDF context choice would lead to unreadable or insecure encryption. Publishing prepared keys and inode info depends on acquire/release barriers. Hardware-wrapped keys must never be used without suitable inline crypto and are restricted to IV_INO_LBLK policies. Missing teardown would leak prepared keys or hold master keys present longer than intended; premature teardown would break live inodes.

## Test/Build Signals
Build signals include availability of configured cipher algorithms and blk-crypto mode constants. Runtime tests should cover every supported mode, missing Crypto API algorithms returning `-ENOPKG`, v1 and v2 key setup, absent key behavior returning success without `fscrypt_has_encryption_key()`, concurrent setup races, new inode creation and context persistence, casefolded directory dirhash setup, key removal triggering inode eviction, and dirty inode preservation in `fscrypt_drop_inode()`.
