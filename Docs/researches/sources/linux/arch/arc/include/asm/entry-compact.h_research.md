# Research: sources/linux/arch/arc/include/asm/entry-compact.h

## Purpose
Declares the ARC architecture interface built around `event_IRQ1` and `event_IRQ2`.

## Important APIs/Data Structures
- Macros/constants such as `event_IRQ1` and `event_IRQ2`: compile-time contract exported by this header.
- Included headers `asm/asm-offsets.h`, `asm/irqflags-compact.h`, and `asm/thread_info.h`: upstream contracts this header extends or wraps.

## Control Flow
This header is controlled primarily at compile time. Preprocessor conditionals such as `CONFIG_ARC_COMPACT_IRQ_LEVELS` and `CONFIG_ARC_CURR_IN_REG` select which macros, structures, or helper declarations become visible to the including translation unit.

## Dependencies
- Header dependencies: `asm/asm-offsets.h`, `asm/irqflags-compact.h`, and `asm/thread_info.h`.
- Configuration coupling: `CONFIG_ARC_COMPACT_IRQ_LEVELS` and `CONFIG_ARC_CURR_IN_REG`.

## Integration Points
This header integrates by defining the compile-time contract used by includers through `event_IRQ1` and `event_IRQ2`.

## Risks
- Header mistakes propagate widely because macros, inline helpers, or structure layouts are compiled into many translation units at once.
- Heavy compile-time branching increases the risk of rarely built configuration combinations drifting out of sync.

## Test/Build Signals
- Compile-time variability is visible through `CONFIG_ARC_COMPACT_IRQ_LEVELS` and `CONFIG_ARC_CURR_IN_REG`.
- No dedicated self-test lives in this file; practical validation comes from architecture builds, boot coverage, and the subsystem paths that exercise the exported interfaces.
