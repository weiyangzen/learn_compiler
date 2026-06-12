# Research: sources/linux/fs/verity/Kconfig

## Purpose
This Kconfig file declares fs-verity support and optional built-in signature verification. `CONFIG_FS_VERITY` enables read-only file-based authenticity protection using per-file Merkle trees, while `CONFIG_FS_VERITY_BUILTIN_SIGNATURES` adds in-kernel PKCS#7 signature verification over fs-verity digests.

## Important APIs/data structures
The file defines config symbols rather than C APIs. `CONFIG_FS_VERITY` selects crypto hash metadata and SHA-256/SHA-512 library support. `CONFIG_FS_VERITY_BUILTIN_SIGNATURES` selects `SYSTEM_DATA_VERIFICATION` and enables signature-specific code paths and sysctl support in the fs-verity sources.

## Control flow
Kconfig exposes fs-verity as a boolean feature gated by page-size constraints. When enabled, the Makefile builds the core fs-verity objects. When built-in signatures are also enabled, `signature.o` is added and runtime initialization allocates the `.fs-verity` keyring.

## Dependencies
`CONFIG_FS_VERITY` depends on `PAGE_SHIFT <= 16` because filesystem Merkle-tree pagecache placement assumes page size at most 64 KiB. It selects crypto hash info and SHA library implementations used by `hash_algs.c`. Built-in signatures depend on fs-verity and system data verification support.

## Integration points
Filesystems such as ext4, f2fs, and btrfs integrate with fs-verity through `struct fsverity_operations` when the symbol is enabled. User-facing ioctls and verification helpers become available to supporting filesystems.

## Risks
The page-size dependency is correctness-sensitive; enabling on unsupported page sizes could break filesystem Merkle-tree caching assumptions. Built-in signatures have policy and attack-surface implications, and the help text warns that alternatives such as userspace verification or IMA may be preferable.

## Test/build signals
Build with `CONFIG_FS_VERITY=y` and with/without `CONFIG_FS_VERITY_BUILTIN_SIGNATURES`. Negative config coverage should confirm fs-verity is unavailable when `PAGE_SHIFT > 16`. Runtime signals include enabling verity on supported filesystems, digest measurement, metadata reads, verified reads, and signature enforcement when configured.
