# Research: sources/linux/fs/verity/open.c

## Purpose
`open.c` initializes and caches per-inode fs-verity metadata when a verity file is opened. It validates descriptors, computes Merkle tree topology, computes the file digest, verifies optional built-in signatures, stores `fsverity_info` in a global rhashtable, and rejects writable opens of verity files.

## Important APIs/data structures
Important APIs include `fsverity_init_merkle_tree_params()`, `fsverity_create_info()`, `fsverity_set_info()`, `__fsverity_get_info()`, `fsverity_get_descriptor()`, `__fsverity_file_open()`, `fsverity_free_info()`, `fsverity_remove_info()`, `fsverity_cleanup_inode()`, and `fsverity_init_info_cache()`. Key state is held in `struct fsverity_info`, `struct merkle_tree_params`, the `fsverity_info_hash` rhashtable, and the `fsverity_info_cachep` slab cache.

## Control flow
`fsverity_init_merkle_tree_params()` validates the hash algorithm and block size, prepares salted hash state, computes Merkle tree levels, level offsets, total tree size, and optional bitmap size constraints. `fsverity_get_descriptor()` asks the filesystem for descriptor size and contents, then validates version, reserved fields, data size, and signature bounds. `fsverity_create_info()` allocates cached info, initializes tree params, copies the root hash, computes the file digest, verifies the signature, and allocates a hash-block verification bitmap for sub-page tree blocks. `__fsverity_file_open()` rejects writable opens and ensures info exists, handling races through rhashtable lookup/insert.

## Dependencies
The file depends on filesystem `get_verity_descriptor`, rhashtable, slab/usercopy caches, SHA/hash helpers, signature hooks, inode page/block sizes, and fs-verity public helpers such as `IS_VERITY` and `fsverity_get_info()`.

## Integration points
Supporting filesystems call `__fsverity_file_open()` from their open path and `fsverity_cleanup_inode()` when evicting inodes. `enable.c` creates and inserts info during enablement. `measure.c`, `read_metadata.c`, and `verify.c` consume cached info.

## Risks
Descriptor validation is security-critical because it gates all later verification. Merkle topology calculations must avoid overflow and excessive bitmap memory. Concurrent opens can race to insert `fsverity_info`; duplicate instances must be freed correctly. Writable opens must be rejected before a verity file can be modified. Mismatched inode size and descriptor `data_size` invalidates metadata.

## Test/build signals
Tests should cover valid opens, writable open rejection, descriptor size errors, reserved bits, wrong data size, invalid salt or signature bounds, unsupported block sizes, too-deep/too-large trees, concurrent opens, inode cleanup, and sub-page block-size bitmap allocation.
