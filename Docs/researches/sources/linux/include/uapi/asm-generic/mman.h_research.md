# Research: sources/linux/include/uapi/asm-generic/mman.h

## Purpose
Defines generic mmap and mlock constants layered on mman-common.h. As an `include/uapi/asm-generic` header, it is part of the user-visible ABI baseline that architectures may include directly or wrap through `asm/...` headers.

## Important APIs/Data Structures
The file exports 11 macro definitions, including object-like constants such as `MAP_GROWSDOWN`, `MAP_DENYWRITE`, `MAP_EXECUTABLE`, `MAP_LOCKED`, `MAP_NORESERVE`, `MCL_CURRENT`, `MCL_FUTURE`, `MCL_ONFAULT`, `SHADOW_STACK_SET_TOKEN`, `SHADOW_STACK_SET_MARKER` and function-like helpers such as none. Referenced or declared structures include none. The dominant constant prefixes are `MAP` (5), `MCL` (3), `SHADOW` (2).

Substantive local helper macros/constants:
- `__ASM_GENERIC_MMAN_H` = `(empty replacement)`
- `MAP_GROWSDOWN` = `0x0100`
- `MAP_DENYWRITE` = `0x0800`
- `MAP_EXECUTABLE` = `0x1000`
- `MAP_LOCKED` = `0x2000`
- `MAP_NORESERVE` = `0x4000`
- `MCL_CURRENT` = `1`
- `MCL_FUTURE` = `2`
- `MCL_ONFAULT` = `4`
- `SHADOW_STACK_SET_TOKEN` = `(1ULL << 0)`
- `SHADOW_STACK_SET_MARKER` = `(1ULL << 1)`

## Control Flow
There is no runtime control flow. The header contributes C preprocessor constants, typedef-facing declarations, and structure layouts that user programs and kernel UAPI compatibility code compile against. Conditional blocks, where present, select architecture word-size or compatibility layout at preprocessing time.

## Dependencies
Direct includes are `<asm-generic/mman-common.h>`. The header may be included through architecture-specific `asm/` wrappers, libc header generation, or other exported Linux UAPI headers.

## Integration Points
Primary consumers are user-space programs, libc implementations, strace/perf-like tooling, and kernel syscall or ioctl interfaces that must agree with these constants and layouts. Architecture ports integrate it by reusing the generic header or overriding selected definitions in arch-specific UAPI headers.

## Risks
These values and layouts are ABI. Renumbering constants, changing structure member order or size, altering word-size conditionals, or replacing empty generic fallbacks with noncompatible definitions can break compiled user programs and cross-architecture header installation. Translators should preserve comments and conditional guards that document ABI quirks.

## Test/Build Signals
Useful signals include `make headers_install`, compiling small user-space include tests against the installed headers, architecture cross-builds that route through asm-generic wrappers, and ABI-oriented tests for syscalls/ioctls using the constants from `mman.h`.
