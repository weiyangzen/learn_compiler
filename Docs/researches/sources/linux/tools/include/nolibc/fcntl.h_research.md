# Research: sources/linux/tools/include/nolibc/fcntl.h

## Purpose

`fcntl.h` implements nolibc file-opening wrappers around `openat()` and `open()`.

## Important APIs and Data Structures

Important APIs are `_sys_openat()`, `openat()`, `_sys_open()`, and `open()`. The public functions are variadic so callers can supply `mode_t` only when creation flags require it.

## Control Flow

`openat()` extracts an optional mode argument, invokes `_sys_openat()`, and maps errors through `__sysret()`. `open()` delegates to `_sys_open()`, which uses either the architecture's `open` syscall or `openat(AT_FDCWD, ...)` fallback depending on syscall availability.

## Dependencies

The header includes `nolibc.h`, `arch.h`, `types.h`, and `sys.h`, and uses Linux file flags from the included UAPI headers.

## Integration Points

It is included by `stdio.h`, `dirent.h`, `unistd.h`, and the nolibc umbrella. It is the file-descriptor creation path for higher-level nolibc file and directory APIs.

## Risks

Variadic mode extraction must match callers using `O_CREAT` or similar flags. Architecture differences around `__NR_open` versus `__NR_openat` must preserve expected path resolution semantics.

## Test and Build Signals

Signals include open/openat success and failure tests, file creation mode checks, invalid path errno checks, and builds on architectures with and without `__NR_open`.
