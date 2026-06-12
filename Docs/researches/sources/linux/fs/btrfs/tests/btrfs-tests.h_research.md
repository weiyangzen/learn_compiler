# Research: sources/linux/fs/btrfs/tests/btrfs-tests.h

## Purpose
This header defines the public interface and logging conventions for Btrfs in-kernel sanity tests. It gates the entire test harness behind `CONFIG_BTRFS_FS_RUN_SANITY_TESTS` and supplies stubs when tests are disabled.

## Important APIs/data structures
Important declarations include `btrfs_run_sanity_tests()`, all individual test entry points, dummy object allocation/free helpers, dummy transaction initialization, `btrfs_new_test_inode()`, and `btrfs_alloc_dummy_device()`. It defines `test_msg()`, `test_err()`, `test_std_err()`, allocation error indices, and cleanup helpers via `DEFINE_FREE` for dummy fs info and block groups.

## Control flow
When sanity tests are enabled, compilation units include this header to access common helpers and report failures uniformly. When tests are disabled, `btrfs_run_sanity_tests()` compiles to a zero-returning inline function and the rest of the test-only surface is omitted.

## Dependencies
The header depends on kernel basic types and cleanup helpers. It forward-declares Btrfs structures so test implementations can include only the production headers they need.

## Integration points
This is the shared contract for all Btrfs selftest files in `fs/btrfs/tests`. It connects the top-level runner in `btrfs-tests.c` with test modules for extent buffers, free space, extent I/O, inodes, qgroups, free-space tree, raid stripe tree, extent maps, delayed refs, chunk allocation, and zoned support.

## Risks
The test entry point declarations must stay synchronized with the implementations and with the runner order. Error enum changes must remain aligned with `test_error[]` in `btrfs-tests.c`. Conditional compilation can hide stale declarations if tests are not built regularly.

## Test/build signals
The strongest signal is a build with `CONFIG_BTRFS_FS_RUN_SANITY_TESTS=y` and successful execution of `btrfs_run_sanity_tests()`. A disabled-test build should still compile callers through the inline stub.
