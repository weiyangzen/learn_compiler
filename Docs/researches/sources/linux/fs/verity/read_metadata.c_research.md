# Research: sources/linux/fs/verity/read_metadata.c

## Purpose
`read_metadata.c` implements `FS_IOC_READ_VERITY_METADATA`, allowing userspace to read a verity file's Merkle tree, descriptor, or built-in signature as byte streams.

## Important APIs/data structures
The exported API is `fsverity_ioctl_read_metadata()`. Internal helpers include `fsverity_read_merkle_tree()`, `fsverity_read_buffer()`, `fsverity_read_descriptor()`, and `fsverity_read_signature()`. It uses `struct fsverity_read_metadata_arg`, `struct fsverity_info`, `struct fsverity_descriptor`, and filesystem `fsverity_operations`.

## Control flow
The ioctl verifies the file has cached verity info, copies the user argument, validates reserved fields and offset overflow, clamps length to `INT_MAX`, and dispatches by metadata type. Merkle tree reads compute the covered page range, optionally trigger filesystem readahead under the invalidate lock, read each Merkle page through `read_merkle_tree_page`, map it locally, copy the requested slice to userspace, and handle signals. Descriptor reads reload and validate the descriptor, suppress the built-in signature by zeroing `sig_size`, and copies the requested range. Signature reads reload the descriptor and returns `-ENODATA` when no signature exists.

## Dependencies
The file depends on cached fs-verity info, filesystem Merkle-tree page operations, descriptor loading from `open.c`, user copy helpers, highmem mappings, page references, signal handling, and optional filesystem readahead support.

## Integration points
Supporting filesystems route the read-metadata ioctl here. `open.c` supplies descriptor loading/validation. `pagecache.c` may provide generic Merkle page helpers behind filesystem operations. The metadata returned is useful for userspace verification, backup, or diagnostics.

## Risks
Offset and length arithmetic must avoid overflow and return values must fit in `int`. Merkle tree reads expose raw metadata but must not read past `tree_size`. Descriptor reads intentionally exclude the built-in signature, while signature reads expose only that signature; mixing these semantics would break ABI expectations. Readahead and page reads must coordinate with pagecache invalidation.

## Test/build signals
Tests should read each metadata type with offsets, short buffers, EOF, absent signature, invalid metadata type, invalid reserved field, offset overflow, bad user pointers, and interrupted large Merkle tree reads. Filesystem tests should verify returned Merkle bytes match stored metadata.
