# Research: sources/linux/fs/crypto/inline_crypt.c

## Purpose
This file implements fscrypt support for inline encryption through blk-crypto. Instead of encrypting file contents in the filesystem layer with Crypto API transforms, it configures bios with encryption keys and data unit numbers so the block layer or hardware performs encryption.

## Important APIs/Data Structures
- `fscrypt_select_encryption_impl()` decides whether a regular encrypted file can use inline crypto.
- `fscrypt_prepare_inline_crypt_key()` initializes and starts using a `struct blk_crypto_key` for a prepared fscrypt key.
- `fscrypt_destroy_inline_crypt_key()` evicts a blk-crypto key from all filesystem block devices and frees it.
- `fscrypt_derive_sw_secret()` asks inline encryption hardware to derive a software secret from a hardware-wrapped key.
- `fscrypt_set_bio_crypt_ctx()`, `fscrypt_mergeable_bio()`, `fscrypt_dio_supported()`, and `fscrypt_limit_io_blocks()` are exported helpers for filesystem I/O paths.
- `fscrypt_get_devices()` abstracts filesystems with multiple block devices via `s_cop->get_devices`.

## Control Flow
Selection checks that the inode is a regular file, the fscrypt mode has a blk-crypto counterpart, the filesystem is mounted with `SB_INLINECRYPT`, IV_INO_LBLK_32 restrictions are satisfied, and every backing block device supports the required crypto mode, data-unit size, DUN byte width, and key type. If all checks pass, the inode's `ci_inlinecrypt` flag is set.

Key preparation allocates a blk-crypto key, initializes it with raw or hardware-wrapped key bytes, starts using it on every backing block device, then publishes it with release semantics for concurrent prepared-key users. Bio preparation computes the DUN by calling `fscrypt_generate_iv()` for the file offset and attaches the key/DUN to the bio. Merge checks ensure the next segment has matching inline-crypto presence, key pointer, and contiguous DUNs. I/O block limiting prevents IV_INO_LBLK_32 DUN wrap within a single bio.

## Dependencies
The file depends on blk-crypto, block devices, bios, superblock flags, buffer heads, fscrypt mode/policy state, memory allocation, and filesystem encryption operations. Hardware-wrapped key support depends on `blk_crypto_derive_sw_secret()` and inline crypto being enabled and mounted.

## Integration Points
`keysetup.c` calls `fscrypt_select_encryption_impl()` before preparing file keys and calls `fscrypt_prepare_inline_crypt_key()` through `fscrypt_prepare_key()` or per-mode hardware-wrapped paths. Filesystem read/write paths call `fscrypt_set_bio_crypt_ctx()`, `fscrypt_mergeable_bio()`, and `fscrypt_limit_io_blocks()`. Direct I/O probing calls `fscrypt_dio_supported()`.

## Risks
Incorrect DUN calculation or merge approval would silently encrypt/decrypt data with the wrong tweak. Multi-device filesystems must provide an accurate device list. Hardware-wrapped keys require inline encryption; allowing them through filesystem-layer crypto would be invalid. IV_INO_LBLK_32 has page/block-size and wraparound restrictions that callers must honor. Key publication relies on acquire/release pairing with `fscrypt_is_key_prepared()`.

## Test/Build Signals
Build signals include `CONFIG_FS_ENCRYPTION_INLINE_CRYPT`, blk-crypto headers, and fallback stubs when inline crypto is disabled. Runtime signals include mount with and without `inlinecrypt`, unsupported-device fallback, hardware-wrapped key rejection without suitable hardware, bio merge refusal across key/DUN boundaries, direct I/O availability only under inline crypto, and block-limiting behavior near IV_INO_LBLK_32 wrap.
