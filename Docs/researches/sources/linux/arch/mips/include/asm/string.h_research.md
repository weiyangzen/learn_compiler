# Research: sources/linux/arch/mips/include/asm/string.h

## Purpose
Advertises that MIPS provides architecture-specific implementations of core memory primitives. It is a lightweight feature-selection header rather than an implementation unit.

## Important APIs/Data Structures
Prominent macros/constants: `__HAVE_ARCH_MEMSET`, `__HAVE_ARCH_MEMCPY`, `__HAVE_ARCH_MEMMOVE`.

## Control Flow
No runtime control flow is present. The effect is entirely at compile time through `__HAVE_ARCH_*` feature macros that redirect generic callers toward arch implementations.

## Dependencies
The header has no direct includes in this snapshot, so its dependencies are mostly implicit: compiler support, surrounding include order, and external definitions referenced by its declarations or macros.

## Integration Points
Included by generic string and memory code paths during compilation so the kernel knows to use MIPS-specific `memset`, `memcpy`, and `memmove` routines.

## Risks
Small surface area, but a wrong feature macro would select the wrong implementation path and could hide missing symbols until link time or runtime benchmarks.

## Test/Build Signals
The file is mostly compile-time metadata or macro glue, so validation comes more from successful inclusion and downstream use than from direct unit-style execution.
