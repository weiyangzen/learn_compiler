# Research: sources/linux/fs/crypto/Kconfig

## Purpose
This Kconfig file defines fscrypt build options for per-file filesystem encryption, algorithm selection, and inline-crypto support.

## Important APIs/Data Structures
- `CONFIG_FS_ENCRYPTION` enables per-file encryption support and selects core crypto/key dependencies.
- `CONFIG_FS_ENCRYPTION_ALGS` lets supporting filesystems pull in default algorithms as modules when possible.
- `CONFIG_FS_ENCRYPTION_INLINE_CRYPT` enables inline encryption hardware integration when block-layer inline crypto is available.

## Control Flow
There is no runtime control flow. These symbols determine which fscrypt objects compile and which crypto algorithms are selected.

## Dependencies
`FS_ENCRYPTION` selects `CRYPTO`, `CRYPTO_SKCIPHER`, AES/SHA libraries, and `KEYS`. `FS_ENCRYPTION_ALGS` selects AES, CBC, CTS, and XTS. Inline crypto depends on both fscrypt and `BLK_INLINE_ENCRYPTION`.

## Integration Points
Filesystems such as ext4, f2fs, ubifs, and cephfs select or use these options when enabling fscrypt support. The symbols control `fs/crypto/Makefile`.

## Risks
The "default algorithms" option does not select every possible algorithm or architecture-optimized implementation; deployments using non-default modes must enable the needed crypto API support separately.

## Test/Build Signals
Build matrix should cover fscrypt disabled, enabled without inline crypto, enabled with algorithm module support, and enabled with inline crypto. Runtime signals include encrypted directory creation and key setup in supported filesystems.
