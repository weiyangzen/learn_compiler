# Research: sources/linux/include/uapi/linux/auxvec.h

## Purpose
`auxvec.h` defines generic Linux auxiliary vector entry types supplied by the kernel to a new userspace program at exec time.

## Important APIs/Data Structures
Constants include `AT_NULL`, `AT_IGNORE`, program header entries `AT_PHDR`/`AT_PHENT`/`AT_PHNUM`, page size, interpreter base, entry point, uid/gid/euid/egid, platform strings, hardware capability entries `AT_HWCAP` through `AT_HWCAP4`, secure execution marker, random bytes, rseq feature size/alignment, executable filename, and minimal signal stack size. Architecture-specific entries come from `asm/auxvec.h`.

## Control Flow
During `execve`, the kernel builds an aux vector on the initial process stack. The dynamic loader and libc scan entries until `AT_NULL`, then use the values for relocation, CPU feature selection, security mode, stack sizing, random canary seeding, and process metadata.

## Dependencies
The header includes `asm/auxvec.h` so architectures can add or override auxiliary vector constants.

## Integration Points
It integrates kernel exec, ELF loaders, dynamic linkers, libc startup, CPU feature dispatch, and security-sensitive runtime initialization.

## Risks
Aux vector numbers are ABI-stable. Misinterpreting pointer-valued entries such as `AT_RANDOM`, `AT_PLATFORM`, and `AT_EXECFN` can break process startup or security hardening. Architecture-specific additions must avoid collisions.

## Test/Build Signals
Signals include libc/dynamic-loader build coverage, `getauxval()` tests, exec-time auxv inspection across architectures, secure-exec tests, and CPU feature dispatch tests for HWCAP entries.
