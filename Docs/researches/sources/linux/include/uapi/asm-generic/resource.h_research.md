# Research: sources/linux/include/uapi/asm-generic/resource.h

## Purpose
Defines generic resource-limit numbers and infinity sentinel values. As an `include/uapi/asm-generic` header, it is part of the user-visible ABI baseline that architectures may include directly or wrap through `asm/...` headers.

## Important APIs/Data Structures
The file exports 19 macro definitions, including object-like constants such as `RLIMIT_CPU`, `RLIMIT_FSIZE`, `RLIMIT_DATA`, `RLIMIT_STACK`, `RLIMIT_CORE`, `RLIMIT_RSS`, `RLIMIT_NPROC`, `RLIMIT_NOFILE`, `RLIMIT_MEMLOCK`, `RLIMIT_AS`, `RLIMIT_LOCKS`, `RLIMIT_SIGPENDING`, `RLIMIT_MSGQUEUE`, `RLIMIT_NICE`, `RLIMIT_RTPRIO`, `RLIMIT_RTTIME`, plus 2 more and function-like helpers such as none. Referenced or declared structures include none. The dominant constant prefixes are `RLIMIT` (16), `RLIM` (2).

Substantive local helper macros/constants:
- `_UAPI_ASM_GENERIC_RESOURCE_H` = `(empty replacement)`
- `RLIMIT_CPU` = `0`
- `RLIMIT_FSIZE` = `1`
- `RLIMIT_DATA` = `2`
- `RLIMIT_STACK` = `3`
- `RLIMIT_CORE` = `4`
- `RLIMIT_RSS` = `5`
- `RLIMIT_NPROC` = `6`
- `RLIMIT_NOFILE` = `7`
- `RLIMIT_MEMLOCK` = `8`
- `RLIMIT_AS` = `9`
- `RLIMIT_LOCKS` = `10`
- `RLIMIT_SIGPENDING` = `11`
- `RLIMIT_MSGQUEUE` = `12`
- `RLIMIT_NICE` = `13`
- `RLIMIT_RTPRIO` = `14`
- ... 3 additional macro definitions in the same header

## Control Flow
There is no runtime control flow. The header contributes C preprocessor constants, typedef-facing declarations, and structure layouts that user programs and kernel UAPI compatibility code compile against. Conditional blocks, where present, select architecture word-size or compatibility layout at preprocessing time.

## Dependencies
Direct includes are none. The header may be included through architecture-specific `asm/` wrappers, libc header generation, or other exported Linux UAPI headers.

## Integration Points
Primary consumers are user-space programs, libc implementations, strace/perf-like tooling, and kernel syscall or ioctl interfaces that must agree with these constants and layouts. Architecture ports integrate it by reusing the generic header or overriding selected definitions in arch-specific UAPI headers.

## Risks
These values and layouts are ABI. Renumbering constants, changing structure member order or size, altering word-size conditionals, or replacing empty generic fallbacks with noncompatible definitions can break compiled user programs and cross-architecture header installation. Translators should preserve comments and conditional guards that document ABI quirks.

## Test/Build Signals
Useful signals include `make headers_install`, compiling small user-space include tests against the installed headers, architecture cross-builds that route through asm-generic wrappers, and ABI-oriented tests for syscalls/ioctls using the constants from `resource.h`.
