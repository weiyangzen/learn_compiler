# Research: sources/linux/arch/arc/include/asm/atomic.h

## Purpose
Declares the ARC architecture interface built around `arch_atomic_read`.

## Important APIs/Data Structures
- Macros/constants such as `arch_atomic_read`: compile-time contract exported by this header.
- Included headers `linux/types.h`, `linux/compiler.h`, `asm/cmpxchg.h`, and `asm/barrier.h`: upstream contracts this header extends or wraps.

## Control Flow
This header is controlled primarily at compile time. Preprocessor conditionals such as `CONFIG_ARC_HAS_LLSC` and `CONFIG_GENERIC_ATOMIC64` select which macros, structures, or helper declarations become visible to the including translation unit.

## Dependencies
- Header dependencies: `linux/types.h`, `linux/compiler.h`, `asm/cmpxchg.h`, `asm/barrier.h`, `asm/smp.h`, and `asm/atomic-llsc.h`.
- Configuration coupling: `CONFIG_ARC_HAS_LLSC` and `CONFIG_GENERIC_ATOMIC64`.

## Integration Points
This header integrates by defining the compile-time contract used by includers through `arch_atomic_read`.

## Risks
- Header mistakes propagate widely because macros, inline helpers, or structure layouts are compiled into many translation units at once.
- Heavy compile-time branching increases the risk of rarely built configuration combinations drifting out of sync.

## Test/Build Signals
- Compile-time variability is visible through `CONFIG_ARC_HAS_LLSC` and `CONFIG_GENERIC_ATOMIC64`.
- No dedicated self-test lives in this file; practical validation comes from architecture builds, boot coverage, and the subsystem paths that exercise the exported interfaces.
