# Research: sources/llvm-project/libc/src/__support/File/linux/dir.cpp

## Purpose
Implements Linux platform hooks for the generic `Dir` class using direct syscalls.

## Important APIs/Data Structures
The file defines `platform_opendir`, `platform_fetch_dirents`, and `platform_closedir`. It uses `syscall_impl`, `ErrorOr`, fcntl open flags, and `cpp::span<uint8_t>`.

## Control Flow
`platform_opendir` opens a directory with `O_RDONLY | O_DIRECTORY | O_CLOEXEC` using `open` or `openat`. `platform_fetch_dirents` calls `getdents64` into the provided buffer. `platform_closedir` calls `close`. Negative syscall returns are converted to positive errno values.

## Dependencies
It depends on generic `dir.h`, OSUtil syscall support, `ErrorOr`, config macros, fcntl macros, and `<sys/syscall.h>`.

## Integration Points
Generic `Dir::open/read/close` call these functions on Linux.

## Risks
Compilation requires `SYS_getdents64` and either `SYS_open` or `SYS_openat`. Returned dirent records must match the generic reader's expectation that Linux `d_reclen` is available.

## Test/Build Signals
Tests should open valid and invalid directories, read entries across multiple `getdents64` fills, and verify close error handling. Build should cover systems with openat-only syscall availability.
