# Research: sources/linux/tools/testing/selftests/filesystems/fuse/fuse_mnt.c

## Purpose
This helper implements a minimal FUSE filesystem with one mutable file, `/test`, for fusectl abort testing.

## Important APIs/Data Structures
Global state is `content`, `content_size`, and `test_path`. `struct fuse_operations memfd_ops` registers `getattr`, `readdir`, `open`, `read`, `write`, and `truncate` callbacks.

## Control Flow
`fuse_main()` dispatches operations. The root directory contains `.`/`..` and `test`. Reads copy from the global buffer, writes reallocate and update it, and truncation either frees or resizes the buffer.

## Dependencies
It depends on libfuse API version 26 and standard file metadata structures.

## Integration Points
`fusectl_test.c` launches this helper against a temporary mountpoint, opens `/test`, writes data, then aborts the FUSE connection through fusectl.

## Risks
The helper is single-process global-state code and is not hardened for concurrent writes. Allocation failure after `realloc()` overwrites the original pointer, which is acceptable for this short-lived test helper but not robust application code.

## Test/Build Signals
The FUSE Makefile builds it as `fuse_mnt`. Runtime success is observed indirectly by `fusectl_test` being able to mount and access `/test`.
