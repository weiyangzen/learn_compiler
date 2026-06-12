# Research: sources/linux/fs/crypto/fscrypt_private.h

## Purpose
This header defines the private fscrypt contracts shared by the fs/crypto implementation. It centralizes on-disk encryption context formats, in-memory policy wrappers, key material limits, prepared key state, inode encryption state, IV layout, HKDF context identifiers, master key lifetime state, and prototypes used by the fscrypt keyring, policy, key setup, inline crypto, filename, and data encryption code.

## Important APIs/Data Structures
- `struct fscrypt_context_v1`, `struct fscrypt_context_v2`, and `union fscrypt_context` model the per-inode on-disk encryption context and nonce.
- `union fscrypt_policy` wraps UAPI policy versions and is accessed through helpers such as `fscrypt_policy_size()`, `fscrypt_policy_contents_mode()`, `fscrypt_policy_fnames_mode()`, `fscrypt_policy_flags()`, and `fscrypt_policy_du_bits()`.
- `struct fscrypt_prepared_key` stores either a Crypto API `crypto_sync_skcipher` transform or, when inline crypto is enabled, a blk-crypto key.
- `struct fscrypt_inode_info` is the in-memory encryption state attached to an inode: prepared encryption key, selected mode, policy, nonce, master-key linkage, direct-key pointer, data-unit size, hashed inode number, and optional dirhash key.
- `union fscrypt_iv` standardizes fscrypt IV/DUN storage, including file data-unit index and DIRECT_KEY nonce variants.
- `struct fscrypt_master_key_secret` and `struct fscrypt_master_key` describe the filesystem-level master key, its secret material, HKDF state, user tracking keyring, decrypted inode list, active/structural refs, prepared per-mode subkeys, and present/incomplete/absent state.
- `struct fscrypt_mode` records mode metadata: names, Crypto API cipher string, key size, security strength, IV size, blk-crypto mode, and one-time implementation logging flags.

## Control Flow
The header provides small inline validators and accessors that downstream files rely on before copying or interpreting contexts and policies. Context size is derived from the version byte, then `fscrypt_context_is_valid()` enforces exact size matches before nonce extraction. Policy helpers hide v1/v2 field differences and derive data-unit bits from policy v2 or the inode block size.

Key handling flows through the prototypes here: keyring code finds or adds `fscrypt_master_key`; keysetup code prepares `fscrypt_inode_info`; inline crypto code selects blk-crypto and publishes `blk_key`; policy code converts contexts to policies and chooses inherited policies. The inline and non-inline builds diverge through `CONFIG_FS_ENCRYPTION_INLINE_CRYPT` stubs, preserving a common caller interface while returning `-EOPNOTSUPP` for unsupported hardware-wrapped or inline-only operations.

## Dependencies
The header depends on fscrypt UAPI definitions, SHA-512 HMAC support, SipHash, blk-crypto definitions, inode/superblock state, kernel refcounts, keyrings, RCU, rwsems, spinlocks, and Crypto API transform types. It assumes filesystem `s_cop` encryption callbacks supply persistent context handling and optional dummy policy handling.

## Integration Points
This is the integration hub for `hkdf.c`, `inline_crypt.c`, `keyring.c`, `keysetup.c`, `keysetup_v1.c`, `policy.c`, filename crypto, and data crypto. Filesystems interact indirectly through exported fscrypt APIs whose private implementations consume these structures, and directly through `s_cop` callbacks referenced by the implementation. The blk-crypto path is isolated behind inline-crypto helpers so callers can use `fscrypt_prepare_key()` and `fscrypt_is_key_prepared()` independent of implementation choice.

## Risks
The most sensitive risks are ABI drift and memory-ordering mistakes. Context and policy sizes must remain synchronized with UAPI and on-disk formats. `fscrypt_inode_info` and `fscrypt_master_key` contain secret material, shared prepared keys, and concurrent lifetime state, so missing zeroization, refcount imbalance, or incorrect acquire/release pairing can leak keys or expose partially initialized keys. Policy flag helpers must be used only after validation; invalid version paths intentionally `BUG()` or warn.

## Test/Build Signals
Build signals include successful compilation with and without `CONFIG_FS_ENCRYPTION_INLINE_CRYPT`, consistency of `FSCRYPT_MODE_MAX`, and `BUILD_BUG_ON()` checks for context size and IV limits. Runtime signals include correct policy/context round trips, key add/remove lifetimes, encrypted inode setup and eviction, direct-key and IV_INO_LBLK modes, dirhash derivation for casefolded encrypted directories, and inline-crypto fallback behavior.
