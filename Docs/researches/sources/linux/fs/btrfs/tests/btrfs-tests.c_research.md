# Research: sources/linux/fs/btrfs/tests/btrfs-tests.c

## Purpose
This file is the Btrfs in-kernel sanity test harness. It creates a pseudo filesystem for test inodes, provides dummy `btrfs_fs_info`, device, root, block group, and transaction helpers, and sequences the enabled Btrfs selftests across supported sectorsize/nodesize combinations.

## Important APIs/data structures
Exported helpers include `btrfs_new_test_inode()`, `btrfs_alloc_dummy_device()`, `btrfs_alloc_dummy_fs_info()`, `btrfs_free_dummy_fs_info()`, `btrfs_free_dummy_root()`, `btrfs_alloc_dummy_block_group()`, `btrfs_free_dummy_block_group()`, `btrfs_init_dummy_transaction()`, `btrfs_init_dummy_trans()`, and `btrfs_run_sanity_tests()`. The file defines `test_error[]` strings matching allocation error indices from `btrfs-tests.h`, a pseudo `file_system_type`, and minimal `super_operations`.

## Control flow
`btrfs_run_sanity_tests()` registers and mounts the pseudo test filesystem, loops through PAGE_SIZE sectorsize and increasing nodesizes up to `BTRFS_MAX_METADATA_BLOCKSIZE`, and runs free-space cache, extent-buffer, extent-io, inode, qgroup, free-space-tree, raid-stripe-tree, delayed-ref, and chunk-allocation tests. After those matrix tests, it runs extent-map tests and zoned tests, then unmounts and unregisters the pseudo filesystem.

Dummy allocation helpers initialize enough Btrfs state for isolated tests: `btrfs_alloc_dummy_fs_info()` allocates `fs_info`, `fs_devices`, `super_copy`, initializes core state, sets geometry and checksum sizes, marks the info as test-only, and attaches it to the pseudo superblock. Cleanup releases extent buffers, mapping trees, dummy devices, qgroups, roots, leak checks, and allocated memory.

## Dependencies
The harness depends on kernel pseudo filesystem support, Btrfs inode allocation/destruction, extent buffer and extent I/O helpers, free-space cache/tree code, mapping-tree cleanup, qgroup cleanup, and block group initialization. It is compiled only when `CONFIG_BTRFS_FS_RUN_SANITY_TESTS` is enabled via the header contract.

## Integration points
All listed test files depend on this harness for dummy filesystem state, logging macros, error strings, and lifecycle cleanup. Production Btrfs code is invoked directly by the tests, but against dummy roots, extent buffers, devices, transactions, and block groups.

## Risks
The dummy structures must remain sufficiently complete as production code evolves. Missing initialization can create false negatives unrelated to the logic under test, while incomplete cleanup can hide leaks or contaminate later test cases. The pseudo superblock is global through `test_mnt`, so tests assume serialized execution.

## Test/build signals
The main signal is `btrfs_run_sanity_tests()` returning zero after all subtests. Failures are reported through `test_err()` and allocation failures through `test_std_err()`. Build coverage requires `CONFIG_BTRFS_FS_RUN_SANITY_TESTS`; otherwise the public entry point is a stub from the header.
