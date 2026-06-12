# Research: sources/linux/arch/m68k/include/uapi/asm/stat.h

## Purpose
Declares m68k architecture-specific constants, types, and inline helpers.

## Important APIs/Data Structures
- Types: `struct __old_kernel_stat`, `struct stat`, `struct stat64`
- Constants/macros: `_M68K_STAT_H`, `STAT64_HAS_BROKEN_ST_INO`

## Control Flow
It then exposes compile-time constants and inline selection logic rather than runtime control flow.

## Dependencies
- Dependencies are mostly implicit via the build system and compile-time configuration symbols visible in the surrounding arch tree.

## Integration Points
This file integrates with the userspace ABI: libc, tooling, and kernel/userspace interfaces consume these constants or structs directly.

## Risks
Because this file is mostly declarative, regressions usually appear indirectly when downstream code compiles against wrong constants, missing declarations, or misselected configuration paths.

## Test/Build Signals
Build signals are downstream compile success for the configurations that include this header. Runtime confidence depends on the subsystem that consumes the exported constants or inline helpers.
