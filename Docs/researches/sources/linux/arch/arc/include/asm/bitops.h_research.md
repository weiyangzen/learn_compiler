# Research: sources/linux/arch/arc/include/asm/bitops.h

## Purpose
Declares the ARC architecture interface built around `constant_fls`, `ffs`, and `ffz`.

## Important APIs/Data Structures
- Inline or declared helpers such as `constant_fls`: entry points consumed by ARC low-level code.
- Macros/constants such as `ffs` and `ffz`: compile-time contract exported by this header.
- Included headers `linux/types.h`, `linux/compiler.h`, `asm-generic/bitops/hweight.h`, and `asm-generic/bitops/fls64.h`: upstream contracts this header extends or wraps.

## Control Flow
This header is controlled primarily at compile time. Preprocessor conditionals such as `CONFIG_ISA_ARCOMPACT` and `CONFIG_ISA_ARCV2` select which macros, structures, or helper declarations become visible to the including translation unit.

## Dependencies
- Header dependencies: `linux/types.h`, `linux/compiler.h`, `asm-generic/bitops/hweight.h`, `asm-generic/bitops/fls64.h`, `asm-generic/bitops/sched.h`, and `asm-generic/bitops/lock.h`.
- Configuration coupling: `CONFIG_ISA_ARCOMPACT` and `CONFIG_ISA_ARCV2`.

## Integration Points
This header integrates by defining the compile-time contract used by includers through `constant_fls`, `ffs`, and `ffz`.

## Risks
- Header mistakes propagate widely because macros, inline helpers, or structure layouts are compiled into many translation units at once.
- Heavy compile-time branching increases the risk of rarely built configuration combinations drifting out of sync.

## Test/Build Signals
- Compile-time variability is visible through `CONFIG_ISA_ARCOMPACT` and `CONFIG_ISA_ARCV2`.
- No dedicated self-test lives in this file; practical validation comes from architecture builds, boot coverage, and the subsystem paths that exercise the exported interfaces.
