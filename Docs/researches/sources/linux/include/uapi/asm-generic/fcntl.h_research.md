# Research: sources/linux/include/uapi/asm-generic/fcntl.h

## Purpose
Defines open flags, fcntl commands, lease/notification constants, and flock structures. As an `include/uapi/asm-generic` header, it is part of the user-visible ABI baseline that architectures may include directly or wrap through `asm/...` headers.

## Important APIs/Data Structures
The file exports 64 macro definitions, including object-like constants such as `O_ACCMODE`, `O_RDONLY`, `O_WRONLY`, `O_RDWR`, `O_CREAT`, `O_EXCL`, `O_NOCTTY`, `O_TRUNC`, `O_APPEND`, `O_NONBLOCK`, `O_DSYNC`, `FASYNC`, `O_DIRECT`, `O_LARGEFILE`, `O_DIRECTORY`, `O_NOFOLLOW`, plus 45 more and function-like helpers such as none. Referenced or declared structures include `flock64`, `f_owner_ex`, `flock`. The dominant constant prefixes are `F` (30), `O` (21), `LOCK` (8), `FASYNC` (1), `FD` (1).

Substantive local helper macros/constants:
- `_ASM_GENERIC_FCNTL_H` = `(empty replacement)`
- `O_ACCMODE` = `00000003`
- `O_RDONLY` = `00000000`
- `O_WRONLY` = `00000001`
- `O_RDWR` = `00000002`
- `O_CREAT` = `00000100`
- `O_EXCL` = `00000200`
- `O_NOCTTY` = `00000400`
- `O_TRUNC` = `00001000`
- `O_APPEND` = `00002000`
- `O_NONBLOCK` = `00004000`
- `O_DSYNC` = `00010000`
- `FASYNC` = `00020000`
- `O_DIRECT` = `00040000`
- `O_LARGEFILE` = `00100000`
- `O_DIRECTORY` = `00200000`
- ... 48 additional macro definitions in the same header

## Control Flow
There is no runtime control flow. The header contributes C preprocessor constants, typedef-facing declarations, and structure layouts that user programs and kernel UAPI compatibility code compile against. Conditional blocks, where present, select architecture word-size or compatibility layout at preprocessing time.

## Dependencies
Direct includes are `<linux/types.h>`. The header may be included through architecture-specific `asm/` wrappers, libc header generation, or other exported Linux UAPI headers.

## Integration Points
Primary consumers are user-space programs, libc implementations, strace/perf-like tooling, and kernel syscall or ioctl interfaces that must agree with these constants and layouts. Architecture ports integrate it by reusing the generic header or overriding selected definitions in arch-specific UAPI headers.

## Risks
These values and layouts are ABI. Renumbering constants, changing structure member order or size, altering word-size conditionals, or replacing empty generic fallbacks with noncompatible definitions can break compiled user programs and cross-architecture header installation. Translators should preserve comments and conditional guards that document ABI quirks.

## Test/Build Signals
Useful signals include `make headers_install`, compiling small user-space include tests against the installed headers, architecture cross-builds that route through asm-generic wrappers, and ABI-oriented tests for syscalls/ioctls using the constants from `fcntl.h`.
