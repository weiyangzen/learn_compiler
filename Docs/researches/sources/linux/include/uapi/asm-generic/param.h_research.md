# Research: sources/linux/include/uapi/asm-generic/param.h

## Purpose
Defines generic user-visible kernel parameters such as HZ, EXEC_PAGESIZE, and hostname length. As an `include/uapi/asm-generic` header, it is part of the user-visible ABI baseline that architectures may include directly or wrap through `asm/...` headers.

## Important APIs/Data Structures
The file exports 6 macro definitions, including object-like constants such as `HZ`, `EXEC_PAGESIZE`, `NOGROUP`, `MAXHOSTNAMELEN` and function-like helpers such as none. Referenced or declared structures include none. The dominant constant prefixes are `HZ` (1), `EXEC` (1), `NOGROUP` (1), `MAXHOSTNAMELEN` (1).

Substantive local helper macros/constants:
- `_UAPI__ASM_GENERIC_PARAM_H` = `(empty replacement)`
- `__USER_HZ` = `100`
- `HZ` = `__USER_HZ`
- `EXEC_PAGESIZE` = `4096`
- `NOGROUP` = `(-1)`
- `MAXHOSTNAMELEN` = `64`

## Control Flow
There is no runtime control flow. The header contributes C preprocessor constants, typedef-facing declarations, and structure layouts that user programs and kernel UAPI compatibility code compile against. Conditional blocks, where present, select architecture word-size or compatibility layout at preprocessing time.

## Dependencies
Direct includes are none. The header may be included through architecture-specific `asm/` wrappers, libc header generation, or other exported Linux UAPI headers.

## Integration Points
Primary consumers are user-space programs, libc implementations, strace/perf-like tooling, and kernel syscall or ioctl interfaces that must agree with these constants and layouts. Architecture ports integrate it by reusing the generic header or overriding selected definitions in arch-specific UAPI headers.

## Risks
These values and layouts are ABI. Renumbering constants, changing structure member order or size, altering word-size conditionals, or replacing empty generic fallbacks with noncompatible definitions can break compiled user programs and cross-architecture header installation. Translators should preserve comments and conditional guards that document ABI quirks.

## Test/Build Signals
Useful signals include `make headers_install`, compiling small user-space include tests against the installed headers, architecture cross-builds that route through asm-generic wrappers, and ABI-oriented tests for syscalls/ioctls using the constants from `param.h`.
