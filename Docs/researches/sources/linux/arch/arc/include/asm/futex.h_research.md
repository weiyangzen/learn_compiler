# Research: sources/linux/arch/arc/include/asm/futex.h

## Purpose
Declares the ARC architecture interface built around `__futex_atomic_op`.

## Important APIs/Data Structures
- Macros/constants such as `__futex_atomic_op`: compile-time contract exported by this header.
- Included headers `linux/futex.h`, `linux/preempt.h`, `linux/uaccess.h`, and `asm/errno.h`: upstream contracts this header extends or wraps.

## Control Flow
This header is controlled primarily at compile time. Preprocessor conditionals such as `CONFIG_ARC_HAS_LLSC` select which macros, structures, or helper declarations become visible to the including translation unit.

## Dependencies
- Header dependencies: `linux/futex.h`, `linux/preempt.h`, `linux/uaccess.h`, and `asm/errno.h`.
- Configuration coupling: `CONFIG_ARC_HAS_LLSC`.

## Integration Points
This header integrates by defining the compile-time contract used by includers through `__futex_atomic_op`.

## Risks
- Header mistakes propagate widely because macros, inline helpers, or structure layouts are compiled into many translation units at once.
- Heavy compile-time branching increases the risk of rarely built configuration combinations drifting out of sync.

## Test/Build Signals
- Compile-time variability is visible through `CONFIG_ARC_HAS_LLSC`.
- No dedicated self-test lives in this file; practical validation comes from architecture builds, boot coverage, and the subsystem paths that exercise the exported interfaces.
