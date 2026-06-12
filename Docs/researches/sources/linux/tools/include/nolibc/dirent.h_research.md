# Research: sources/linux/tools/include/nolibc/dirent.h

## Purpose

`dirent.h` implements minimal directory iteration for nolibc using `getdents64()`. It provides small `DIR` and `dirent` abstractions without allocating directory stream state.

## Important APIs and Data Structures

Important APIs and structures are `struct dirent`, opaque `DIR`, `fdopendir()`, `opendir()`, `closedir()`, and `readdir_r()`. A `DIR *` encodes the file descriptor as `~fd`, matching the style used by nolibc `FILE *`.

## Control Flow

`opendir()` opens the path read-only and wraps the descriptor with `fdopendir()`. `readdir_r()` calls `_sys_getdents64()` into an aligned stack buffer, returns end-of-directory on zero bytes, seeks back to the returned `d_off` so unreturned entries are not skipped, then copies inode and name to the caller's `struct dirent`.

## Dependencies

The header includes `compiler.h`, `stdint.h`, `types.h`, `fcntl.h`, and `<linux/limits.h>`. It also depends on syscall helpers from `sys.h`, `linux_dirent64`, `strlcpy()`, `open()`, `close()`, and `_sys_lseek()`.

## Integration Points

It is part of the nolibc umbrella and bridges Linux `getdents64` records to libc-like directory APIs for tests and simple tools.

## Risks

The stream has no persistent buffer, so each `readdir_r()` call relies on seeking to `d_off`; this assumes a seekable directory file descriptor and can be less efficient than buffered libc implementations. The deprecated `readdir_r()` shape is used for minimalism.

## Test and Build Signals

Signals include opening existing and missing directories, iterating multi-entry directories without skipping names, detecting invalid descriptors, and cross-architecture builds where `struct linux_dirent64` alignment matters.
