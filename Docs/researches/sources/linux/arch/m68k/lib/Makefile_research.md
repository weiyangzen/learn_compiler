# Research: sources/linux/arch/m68k/lib/Makefile

## Purpose
This Makefile selects the architecture-specific support routines that should be built into `arch/m68k/lib`.

## Important APIs/data structures
It populates `lib-y` with `memcpy.o`, `memset.o`, and `memmove.o`, conditionally adds `uaccess.o` for MMU builds, software multiply/divide/modulo helpers when the CPU lacks wide mul/div support, and `checksum.o` unless `CONFIG_GENERIC_CSUM` is enabled.

## Control flow
There is no runtime flow; kbuild evaluates config conditions and compiles the corresponding object list into the arch library.

## Dependencies
It depends on kbuild conventions and config symbols such as `CONFIG_MMU`, `CONFIG_CPU_HAS_NO_MULDIV64`, and `CONFIG_GENERIC_CSUM`.

## Integration points
The selected objects supply low-level libc-style routines, checksum helpers, and user-memory access primitives used throughout the m68k port and generic kernel code.

## Risks
Because these routines replace generic helpers, mis-selection can silently alter semantics or performance. The `CONFIG_CPU_HAS_NO_MULDIV64` gating is especially important for older cores.

## Test/build signals
Build signals are the expected object list under each config. Runtime signals are correct behavior and performance of the chosen low-level helpers.
