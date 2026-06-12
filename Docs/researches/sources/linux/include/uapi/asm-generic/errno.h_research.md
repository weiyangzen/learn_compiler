# Research: sources/linux/include/uapi/asm-generic/errno.h

## Purpose
Defines extended Linux errno assignments layered on asm-generic/errno-base.h. As an `include/uapi/asm-generic` header, it is part of the user-visible ABI baseline that architectures may include directly or wrap through `asm/...` headers.

## Important APIs/Data Structures
The file exports 102 macro definitions, including object-like constants such as `EDEADLK`, `ENAMETOOLONG`, `ENOLCK`, `ENOSYS`, `ENOTEMPTY`, `ELOOP`, `EWOULDBLOCK`, `ENOMSG`, `EIDRM`, `ECHRNG`, `EL2NSYNC`, `EL3HLT`, `EL3RST`, `ELNRNG`, `EUNATCH`, `ENOCSI`, plus 85 more and function-like helpers such as none. Referenced or declared structures include none. The dominant constant prefixes are `EDEADLK` (1), `ENAMETOOLONG` (1), `ENOLCK` (1), `ENOSYS` (1), `ENOTEMPTY` (1), `ELOOP` (1), `EWOULDBLOCK` (1), `ENOMSG` (1).

Substantive local helper macros/constants:
- `_ASM_GENERIC_ERRNO_H` = `(empty replacement)`
- `EDEADLK` = `35`
- `ENAMETOOLONG` = `36`
- `ENOLCK` = `37`
- `ENOSYS` = `38`
- `ENOTEMPTY` = `39`
- `ELOOP` = `40`
- `EWOULDBLOCK` = `EAGAIN`
- `ENOMSG` = `42`
- `EIDRM` = `43`
- `ECHRNG` = `44`
- `EL2NSYNC` = `45`
- `EL3HLT` = `46`
- `EL3RST` = `47`
- `ELNRNG` = `48`
- `EUNATCH` = `49`
- ... 86 additional macro definitions in the same header

## Control Flow
There is no runtime control flow. The header contributes C preprocessor constants, typedef-facing declarations, and structure layouts that user programs and kernel UAPI compatibility code compile against. Conditional blocks, where present, select architecture word-size or compatibility layout at preprocessing time.

## Dependencies
Direct includes are `<asm-generic/errno-base.h>`. The header may be included through architecture-specific `asm/` wrappers, libc header generation, or other exported Linux UAPI headers.

## Integration Points
Primary consumers are user-space programs, libc implementations, strace/perf-like tooling, and kernel syscall or ioctl interfaces that must agree with these constants and layouts. Architecture ports integrate it by reusing the generic header or overriding selected definitions in arch-specific UAPI headers.

## Risks
These values and layouts are ABI. Renumbering constants, changing structure member order or size, altering word-size conditionals, or replacing empty generic fallbacks with noncompatible definitions can break compiled user programs and cross-architecture header installation. Translators should preserve comments and conditional guards that document ABI quirks.

## Test/Build Signals
Useful signals include `make headers_install`, compiling small user-space include tests against the installed headers, architecture cross-builds that route through asm-generic wrappers, and ABI-oriented tests for syscalls/ioctls using the constants from `errno.h`.
