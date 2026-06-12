# Research: sources/linux/arch/hexagon/include/asm/unistd.h

## Purpose
This header defines the Hexagon-facing interface surface for `sources/linux/arch/hexagon/include/asm/unistd.h`. It packages inline helpers, constants, and type contracts that other architecture or generic kernel code includes to access the behavior represented by `__ARCH_WANT_STAT64`, `__ARCH_WANT_SYS_CLONE`, `__ARCH_WANT_SYS_VFORK`, and `__ARCH_WANT_SYS_FORK`.

## Important APIs/Data Structures
Important constants/macros: `__ARCH_WANT_STAT64`, `__ARCH_WANT_SYS_CLONE`, `__ARCH_WANT_SYS_VFORK`, `__ARCH_WANT_SYS_FORK`, and `__ARCH_BROKEN_SYS_CLONE3`. Direct dependencies exposed in the file include `uapi/asm/unistd.h`.

## Control Flow
There is little standalone runtime flow in the header itself. Instead, call sites in including translation units expand the inline helpers or macros here, so the effective flow is determined by how those units use the exported operations and constants.

## Dependencies
Header-level dependencies: `uapi/asm/unistd.h`.

## Integration Points
This header is an integration seam: architecture `.c` files and generic kernel code include it to obtain Hexagon-specific implementations or constants. The real integration point is therefore every translation unit that depends on the declarations exported here.

## Risks
Inline assembly, macros, or type definitions in headers can create wide fan-out regressions because many translation units compile them independently. Constant or macro contract changes around `__ARCH_WANT_STAT64`, `__ARCH_WANT_SYS_CLONE`, `__ARCH_WANT_SYS_VFORK`, and `__ARCH_WANT_SYS_FORK` may silently break callers.

## Test/Build Signals
Build health is signaled first by successful architecture compilation with the relevant config options enabled. Runtime confidence comes from subsystem-specific kernel selftests, boot smoke tests, and architecture exercisers for the touched area.
