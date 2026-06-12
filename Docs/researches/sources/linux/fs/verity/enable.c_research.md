# Research: sources/linux/fs/verity/enable.c

## Purpose
`enable.c` implements `FS_IOC_ENABLE_VERITY`, which turns a regular file into an fs-verity file. It validates user arguments, stabilizes the file against writes, builds and writes the Merkle tree, constructs and verifies the fs-verity descriptor, caches `fsverity_info`, and asks the filesystem to finalize verity enablement.

## Important APIs/data structures
The exported API is `fsverity_ioctl_enable(struct file *filp, const void __user *uarg)`. Internal helpers include `build_merkle_tree()`, `hash_one_block()`, `write_merkle_tree_block()`, and `enable_verity()`. Important data includes `struct fsverity_enable_arg`, `struct fsverity_descriptor`, `struct merkle_tree_params`, `struct fsverity_info`, and local `struct block_buffer` for pending data/tree/root hash blocks.

## Control flow
The ioctl copies and validates the user argument, checks file permissions and type, takes a mount write reference, and calls `deny_write_access()` to stabilize file contents. `enable_verity()` builds a descriptor from user salt/signature and inode size, initializes Merkle parameters, calls filesystem `begin_enable_verity()` under inode lock, builds the Merkle tree without holding the inode lock, creates and hashes descriptor info through `fsverity_create_info()`, inserts it into the global info table, and calls filesystem `end_enable_verity()` under inode lock. On tree or metadata failure it rolls back by calling `end_enable_verity()` with a `NULL` descriptor.

## Dependencies
The file depends on filesystem-specific `s_vop` operations, kernel read helpers, mount write accounting, write-denial helpers, user copy APIs, hashing utilities, tracing, and signal/cond-resched handling for long tree builds. It uses descriptor and metadata helpers declared in `fsverity_private.h`.

## Integration points
Supporting filesystems route their enable ioctl to `fsverity_ioctl_enable()` and provide `begin_enable_verity`, `write_merkle_tree_block`, and `end_enable_verity`. The produced descriptor is later read by `open.c`, measured by `measure.c`, exposed by `read_metadata.c`, and used by `verify.c`.

## Risks
Correctness depends on file data staying stable between descriptor creation and finalization; `deny_write_access()` and filesystem write restrictions are critical. Long Merkle tree builds must handle signals and short reads. Rollback must leave filesystem metadata consistent. Pagecache is intentionally not dropped after enable, leaving a documented residual race where stale pages may survive; the code accepts that tradeoff. Argument bounds for salt, signature, block size, and reserved fields are ABI-sensitive.

## Test/build signals
Tests should cover enabling on regular read-only fds with write permission, rejection of writable fds, append-only files, directories, non-regular files, invalid block sizes, invalid reserved fields, oversized salt/signature, unsupported hash algorithms, interrupted builds, filesystem callback failures, and rollback. Runtime verification should confirm reads validate against the generated tree.
