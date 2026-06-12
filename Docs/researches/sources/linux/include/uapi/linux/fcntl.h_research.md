# Research: sources/linux/include/uapi/linux/fcntl.h

## Purpose
This header extends architecture fcntl definitions with Linux-specific `fcntl` commands, seals, write-life hints, delegation structs, directory notification masks, special fd values, and `*at` syscall flags.

## Important APIs/Data Structures
Commands include lease operations, `F_NOTIFY`, descriptor queries, lock cancellation, `F_DUPFD_CLOEXEC`, pipe sizing, sealing, write-life hints, and delegations. `struct delegation` carries delegation lock type. Directory notification masks include `DN_ACCESS`, `DN_MODIFY`, and related events. Special fd constants include `AT_FDCWD`, pidfd self constants, pidfs/nsfs roots, and `FD_INVALID`. `AT_*` flags cover symlink handling, statx sync, recursive operation, renameat2, faccessat, unlinkat, file handles, and exec checking.

## Control Flow
There is no code flow. Userspace passes command IDs and flags to `fcntl` or `*at` syscalls, and the kernel interprets overlapping per-syscall flag values in the context of the specific syscall.

## Dependencies
It includes `asm/fcntl.h`, `linux/openat2.h`, and `linux/types.h`.

## Integration Points
It is central to libc, file-management tools, memfd sealing users, pipe tuners, storage hinting, NFS/delegation-aware tools, and pathname-resolution syscalls.

## Risks
Some `AT_*` values intentionally overlap across syscalls, so generic flag validation can be wrong. Special negative fd constants must not be confused with ordinary error returns. Seals and delegation commands are stable ABI and should remain append-only.

## Test/Build Signals
Build checks include architecture UAPI compilation. Runtime tests should cover `fcntl` command availability, memfd seals, pipe sizes, write-life hints, directory notifications, and syscall-specific `AT_*` flag behavior.
