# Research: sources/linux/arch/arc/include/asm/delay.h

## Purpose
Declares the ARC architecture interface built around `__delay`, `__udelay`, and `udelay`.

## Important APIs/Data Structures
- Inline or declared helpers such as `__delay` and `__udelay`: entry points consumed by ARC low-level code.
- Macros/constants such as `udelay`: compile-time contract exported by this header.
- Included headers `asm-generic/types.h` and `asm/param.h`: upstream contracts this header extends or wraps.

## Control Flow
This header is controlled primarily at compile time. Preprocessor conditionals select which macros, structures, or helper declarations become visible to the including translation unit.

## Dependencies
- Header dependencies: `asm-generic/types.h` and `asm/param.h`.

## Integration Points
This header integrates by defining the compile-time contract used by includers through `__delay`, `__udelay`, and `udelay`.

## Risks
- Header mistakes propagate widely because macros, inline helpers, or structure layouts are compiled into many translation units at once.
- Heavy compile-time branching increases the risk of rarely built configuration combinations drifting out of sync.

## Test/Build Signals
- The main build signal is successful inclusion of architecture headers such as `asm-generic/types.h` and `asm/param.h`.
- No dedicated self-test lives in this file; practical validation comes from architecture builds, boot coverage, and the subsystem paths that exercise the exported interfaces.
