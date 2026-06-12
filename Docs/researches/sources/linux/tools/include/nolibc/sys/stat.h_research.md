# Research: sources/linux/tools/include/nolibc/sys/stat.h

## Purpose

`sys/stat.h` implements nolibc file status wrappers using `statx()` as the common backend.

## Important APIs and Data Structures

Important APIs are `_sys_statx()`, `statx()`, `fstatat()`, `stat()`, `fstat()`, and `lstat()`. The conversion target is nolibc `struct stat`, populated from Linux `struct statx`.

## Control Flow

`_sys_statx()` calls `__NR_statx` when available or returns `-ENOSYS` through `__nolibc_enosys()`. `fstatat()` requests `STATX_BASIC_STATS`, maps device numbers through `makedev()`, copies mode, ownership, size, block, and timestamp fields, and the convenience wrappers pass the appropriate directory fd and flags.

## Dependencies

The header includes `../nolibc.h`, `../arch.h`, `../types.h`, `../sys.h`, and `../sys/sysmacros.h`.

## Integration Points

It is included by the nolibc umbrella and provides stat data for file tools, directory code, and applications expecting the standard stat family.

## Risks

Architectures or kernels without `statx` will return `ENOSYS`; there are no older stat syscall fallbacks here. Field translation must preserve device encoding and nanosecond timestamps.

## Test and Build Signals

Signals include stat/fstat/lstat tests for regular files and symlinks, device major/minor checks, timestamp checks, and ENOSYS fallback builds where `__NR_statx` is absent.
