# Research: sources/llvm-project/libc/include/llvm-libc-macros/linux/fcntl-macros.h

## Purpose

`sources/llvm-project/libc/include/llvm-libc-macros/linux/fcntl-macros.h` provides platform-specific macro definitions for open, file-status, and descriptor-control flag constants.

## Important APIs and Data Structures

Important macros exported or controlled here include `O_CLOEXEC`, `O_CREAT`, `O_PATH`, `O_DIRECTORY`, `O_EXCL`, `O_NOCTTY`, `O_NOFOLLOW`, `O_TRUNC`, `O_TMPFILE`, `O_APPEND`, `O_DSYNC`, `O_NONBLOCK`, `O_SYNC`, `O_ACCMODE`, `O_RDONLY`, `O_RDWR`, `O_WRONLY`, `AT_FDCWD`, `AT_REMOVEDIR`, `AT_SYMLINK_NOFOLLOW`, `AT_EMPTY_PATH`, `AT_EACCESS`, `F_DUPFD`, `F_GETFD`, and 23 more.

## Control Flow

The header is consumed through normal preprocessing: include guards prevent duplicate definitions, conditional blocks select target-specific values, and public headers include this macro bundle through HdrGen metadata.

## Dependencies

Direct includes are none declared. Conditional compilation keys visible in the file include `__aarch64__`, `defined(_LARGEFILE64_SOURCE)`.

## Integration Points

HdrGen YAML specs and public headers include this file to expose standard/POSIX constants without duplicating values in every generated header. Platform subdirectories override or fill in the generic wrappers for the selected target OS.

## Risks

Macro values are ABI-visible and often must match compiler builtins, Linux UAPI values, POSIX constants, or UEFI calling conventions exactly. Function-like macros also risk double evaluation or type assumptions if changed casually.

## Test/Build Signals

Build signals are successful preprocessing on supported targets and absence of duplicate macro redefinition warnings. Test signals include compile-time assertions for representative values, public-header include tests, and platform matrix builds for conditional branches.
