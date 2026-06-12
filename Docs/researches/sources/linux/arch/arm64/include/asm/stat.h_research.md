# Research: sources/linux/arch/arm64/include/asm/stat.h

## Purpose
This header defines the compat `stat64` layout needed when arm64 runs 32-bit userspace.

## Important APIs/data structures
Its key export is `struct stat64` under `CONFIG_COMPAT`, including `STAT64_HAS_BROKEN_ST_INO` and the compat-sized time, inode, and block fields needed by AArch32 ABI expectations.

## Control flow
There is no runtime logic. The only branching is compile-time: the compat layout exists only when `CONFIG_COMPAT` is enabled.

## Dependencies
It depends on `uapi/asm/stat.h`, `linux/time.h`, and `asm/compat.h`.

## Integration points
Compat stat-family syscalls and copy-to-user paths rely on this exact layout when serving 32-bit tasks on arm64.

## Risks
This is user ABI. The comments explicitly note that the compat `struct stat64` differs from the generic version, so replacing it with a generic layout would break userspace.

## Test/build signals
Validation comes from compat syscall tests for `stat64` and related interfaces. There are no internal assertions in the header.
