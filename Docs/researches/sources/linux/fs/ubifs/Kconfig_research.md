# Research: sources/linux/fs/ubifs/Kconfig

## Purpose
This Kconfig file defines UBIFS filesystem configuration, including base filesystem support, compressor options, atime behavior, xattrs, security labels, and authentication.

## Important APIs/data structures
The base symbol is `UBIFS_FS`, a tristate depending on `MTD_UBI` and selecting CRC, crypto, hash-info, encryption support, and xattr support depending on enabled features. Subsymbols include `UBIFS_FS_ADVANCED_COMPR`, `UBIFS_FS_LZO`, `UBIFS_FS_ZLIB`, `UBIFS_FS_ZSTD`, `UBIFS_ATIME_SUPPORT`, `UBIFS_FS_XATTR`, `UBIFS_FS_SECURITY`, and `UBIFS_FS_AUTHENTICATION`.

## Control flow
Kconfig selection controls which UBIFS object files and crypto features are compiled. Compressor symbols default to enabled when advanced compression choices are visible. Authentication selects `KEYS`, `CRYPTO_HMAC`, and `SYSTEM_DATA_VERIFICATION` but requires the user to choose an actual hash algorithm elsewhere.

## Dependencies
UBIFS depends on UBI over MTD. Compression options depend on kernel crypto implementations. Encryption selects xattr and encryption algorithm support. Security labels depend on xattrs. Authentication depends on keys, HMAC, and signature verification infrastructure.

## Integration points
The Makefile uses these symbols to include `ubifs.o`, `crypto.o`, `xattr.o`, and `auth.o`. Runtime UBIFS mount behavior depends on whether compression, xattr, security, atime, encryption, and authentication support were compiled.

## Risks
Disabling compressors can make existing filesystems unreadable if they contain data compressed with those algorithms. Enabling atime increases writes and flash wear. Authentication support does not auto-select a hash algorithm, so misconfiguration can produce unusable authentication mounts.

## Test/build signals
Build matrix signals include UBIFS as built-in, module, or disabled; compressor combinations; encryption/xattr/security combinations; and authentication builds. Runtime signals include mounting UBI volumes with selected compressors and authenticated images.
