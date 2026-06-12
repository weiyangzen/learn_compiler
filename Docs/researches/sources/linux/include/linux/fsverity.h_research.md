# Research: sources/linux/include/linux/fsverity.h

## Purpose
This header declares the filesystem-to-fs-verity interface for read-only file authenticity verification. It exposes operations filesystems implement to enable verity, store descriptors, read Merkle tree pages, and let common fs-verity code verify file data.

## Important APIs/Data Structures
`FS_VERITY_MAX_DIGEST_SIZE` and `FS_VERITY_MAX_DESCRIPTOR_SIZE` bound digest and descriptor handling. `struct fsverity_operations` contains filesystem callbacks: `begin_enable_verity`, `end_enable_verity`, `get_verity_descriptor`, `read_merkle_tree_page`, optional `readahead_merkle_tree`, and `write_merkle_tree_block`. Public helpers include `fsverity_active()`, `fsverity_get_info()`, `fsverity_file_open()`, ioctl entry points, digest retrieval, read metadata, bio/block verification, and generic Merkle tree read/readahead helpers.

## Control Flow
Enablement begins with a readonly file, filesystem preparation, Merkle tree writes, and descriptor persistence in `end_enable_verity()`. On open, `fsverity_file_open()` calls the configured implementation only for `IS_VERITY()` inodes. Reads obtain `fsverity_info`, readahead Merkle pages, and verify folios or bios before data is trusted.

## Dependencies
The header depends on VFS inode/file types, folios/pages, bios, workqueues, crypto hash metadata, SHA-2 sizes, and the UAPI fsverity ioctl definitions.

## Integration Points
Filesystems plug `struct fsverity_operations` into their inode/superblock machinery. fscrypt integration requires calling verity open handling after fscrypt open handling so encrypted metadata can be read.

## Risks
Memory ordering in `fsverity_active()` pairs with setting `S_VERITY`; weakening it can expose uninitialized verity info. Disabled-config stubs return `-EOPNOTSUPP` or warn for verification paths, so callers must handle unsupported kernels cleanly. Descriptor sizing and page-vs-block semantics are easy integration mistakes.

## Test/Build Signals
Compile with and without `CONFIG_FS_VERITY`. Runtime signals include fs-verity ioctl tests, digest measurement tests, corrupt-data verification failures, encrypted verity files, and filesystem-specific enable/open/read paths.
