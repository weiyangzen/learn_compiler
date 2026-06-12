# Research: sources/linux/include/uapi/asm-generic/errno-base.h

## Purpose
Defines base Linux errno integer assignments shared with user space. As an `include/uapi/asm-generic` header, it is part of the user-visible ABI baseline that architectures may include directly or wrap through `asm/...` headers.

## Important APIs/Data Structures
The file exports 35 macro definitions, including object-like constants such as `EPERM`, `ENOENT`, `ESRCH`, `EINTR`, `EIO`, `ENXIO`, `E2BIG`, `ENOEXEC`, `EBADF`, `ECHILD`, `EAGAIN`, `ENOMEM`, `EACCES`, `EFAULT`, `ENOTBLK`, `EBUSY`, plus 18 more and function-like helpers such as none. Referenced or declared structures include none. The dominant constant prefixes are `EPERM` (1), `ENOENT` (1), `ESRCH` (1), `EINTR` (1), `EIO` (1), `ENXIO` (1), `E2BIG` (1), `ENOEXEC` (1).

Substantive local helper macros/constants:
- `_ASM_GENERIC_ERRNO_BASE_H` = `(empty replacement)`
- `EPERM` = `1`
- `ENOENT` = `2`
- `ESRCH` = `3`
- `EINTR` = `4`
- `EIO` = `5`
- `ENXIO` = `6`
- `E2BIG` = `7`
- `ENOEXEC` = `8`
- `EBADF` = `9`
- `ECHILD` = `10`
- `EAGAIN` = `11`
- `ENOMEM` = `12`
- `EACCES` = `13`
- `EFAULT` = `14`
- `ENOTBLK` = `15`
- ... 19 additional macro definitions in the same header

## Control Flow
There is no runtime control flow. The header contributes C preprocessor constants, typedef-facing declarations, and structure layouts that user programs and kernel UAPI compatibility code compile against. Conditional blocks, where present, select architecture word-size or compatibility layout at preprocessing time.

## Dependencies
Direct includes are none. The header may be included through architecture-specific `asm/` wrappers, libc header generation, or other exported Linux UAPI headers.

## Integration Points
Primary consumers are user-space programs, libc implementations, strace/perf-like tooling, and kernel syscall or ioctl interfaces that must agree with these constants and layouts. Architecture ports integrate it by reusing the generic header or overriding selected definitions in arch-specific UAPI headers.

## Risks
These values and layouts are ABI. Renumbering constants, changing structure member order or size, altering word-size conditionals, or replacing empty generic fallbacks with noncompatible definitions can break compiled user programs and cross-architecture header installation. Translators should preserve comments and conditional guards that document ABI quirks.

## Test/Build Signals
Useful signals include `make headers_install`, compiling small user-space include tests against the installed headers, architecture cross-builds that route through asm-generic wrappers, and ABI-oriented tests for syscalls/ioctls using the constants from `errno-base.h`.
