# Research: sources/linux/arch/arc/include/asm/barrier.h

## Purpose
Declares the ARC architecture interface built around `mb` and `rmb`.

## Important APIs/Data Structures
- Macros/constants such as `mb`, `rmb`, and `wmb`: compile-time contract exported by this header.
- Included headers `asm-generic/barrier.h`: upstream contracts this header extends or wraps.

## Control Flow
This header is controlled primarily at compile time. Preprocessor conditionals such as `CONFIG_ISA_ARCV2` select which macros, structures, or helper declarations become visible to the including translation unit.

## Dependencies
- Header dependencies: `asm-generic/barrier.h`.
- Configuration coupling: `CONFIG_ISA_ARCV2`.

## Integration Points
This header integrates by defining the compile-time contract used by includers through `mb`, `rmb`, and `wmb`.

## Risks
- Header mistakes propagate widely because macros, inline helpers, or structure layouts are compiled into many translation units at once.
- Heavy compile-time branching increases the risk of rarely built configuration combinations drifting out of sync.

## Test/Build Signals
- Compile-time variability is visible through `CONFIG_ISA_ARCV2`.
- No dedicated self-test lives in this file; practical validation comes from architecture builds, boot coverage, and the subsystem paths that exercise the exported interfaces.
