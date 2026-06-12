# Research: sources/linux/tools/testing/selftests/filesystems/overlayfs/dev_in_maps.c

## Purpose
This test verifies that a file mapped from overlayfs shows the same device and inode in `/proc/self/maps` as returned by `statx()`.

## Important APIs/Data Structures
`get_file_dev_and_inode()` parses `/proc/self/maps` for the mapping start address and fills a `struct statx`-like dev/inode subset. `ovl_mount()` constructs a tmpfs-backed overlay mount using the new mount API.

## Control Flow
`main()` checks overlayfs can be opened, unshares a mount namespace, makes mounts slave, sets a one-test kselftest plan, and calls `test()`. `test()` mounts overlayfs, creates a file, mmaps it, parses `/proc/self/maps`, calls `statx()` on the file fd, and compares major/minor/inode values.

## Dependencies
It depends on overlayfs, tmpfs, mmap, `/proc/self/maps`, `statx`, mount namespaces, and `wrappers.h` syscall helpers.

## Integration Points
The test validates consistency between VFS file identity and procfs memory map reporting for overlayfs.

## Risks
The maps parser assumes a conventional `/proc/self/maps` line format and exact mapping start match. Overlayfs setup can skip/fail on unsupported kernels.

## Test/Build Signals
Passing output reports `devices are matched`; setup failures skip or return failure through kselftest helpers.
