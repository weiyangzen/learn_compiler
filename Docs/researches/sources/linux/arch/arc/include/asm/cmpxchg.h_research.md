# Research: sources/linux/arch/arc/include/asm/cmpxchg.h

## Purpose
Declares the ARC architecture interface built around `__cmpxchg` and `arch_cmpxchg_relaxed`.

## Important APIs/Data Structures
- Macros/constants such as `__cmpxchg`, `arch_cmpxchg_relaxed`, `arch_cmpxchg`, `__arch_xchg`, `arch_xchg_relaxed`, and `arch_xchg`: compile-time contract exported by this header.
- Included headers `linux/build_bug.h`, `linux/types.h`, `linux/cmpxchg-emu.h`, and `asm/barrier.h`: upstream contracts this header extends or wraps.

## Control Flow
This header is controlled primarily at compile time. Preprocessor conditionals such as `CONFIG_ARC_HAS_LLSC` select which macros, structures, or helper declarations become visible to the including translation unit.

## Dependencies
- Header dependencies: `linux/build_bug.h`, `linux/types.h`, `linux/cmpxchg-emu.h`, `asm/barrier.h`, and `asm/smp.h`.
- Configuration coupling: `CONFIG_ARC_HAS_LLSC`.

## Integration Points
This header integrates by defining the compile-time contract used by includers through `__cmpxchg`, `arch_cmpxchg_relaxed`, and `arch_cmpxchg`.

## Risks
- Header mistakes propagate widely because macros, inline helpers, or structure layouts are compiled into many translation units at once.
- Heavy compile-time branching increases the risk of rarely built configuration combinations drifting out of sync.

## Test/Build Signals
- Compile-time variability is visible through `CONFIG_ARC_HAS_LLSC`.
- No dedicated self-test lives in this file; practical validation comes from architecture builds, boot coverage, and the subsystem paths that exercise the exported interfaces.
