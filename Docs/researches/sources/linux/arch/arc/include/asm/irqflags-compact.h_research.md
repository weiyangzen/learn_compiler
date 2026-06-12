# Research: sources/linux/arch/arc/include/asm/irqflags-compact.h

## Purpose
Declares the ARC architecture interface built around `arch_local_irq_save`, `arch_local_irq_restore`, `STATUS_E1_BIT`, and `STATUS_E2_BIT`.

## Important APIs/Data Structures
- Inline or declared helpers such as `arch_local_irq_save`, `arch_local_irq_restore`, `arch_local_irq_enable`, `arch_local_irq_disable`, and `arch_local_save_flags`: entry points consumed by ARC low-level code.
- Macros/constants such as `STATUS_E1_BIT`, `STATUS_E2_BIT`, `STATUS_A1_BIT`, `STATUS_A2_BIT`, `STATUS_AE_BIT`, and `STATUS_E1_MASK`: compile-time contract exported by this header.
- Included headers `asm/arcregs.h`: upstream contracts this header extends or wraps.

## Control Flow
This header is controlled primarily at compile time. Preprocessor conditionals such as `CONFIG_ARC_COMPACT_IRQ_LEVELS` and `CONFIG_TRACE_IRQFLAGS` select which macros, structures, or helper declarations become visible to the including translation unit.

## Dependencies
- Header dependencies: `asm/arcregs.h`.
- Configuration coupling: `CONFIG_ARC_COMPACT_IRQ_LEVELS` and `CONFIG_TRACE_IRQFLAGS`.

## Integration Points
This header integrates by defining the compile-time contract used by includers through `arch_local_irq_save`, `arch_local_irq_restore`, `arch_local_irq_enable`, `STATUS_E1_BIT`, `STATUS_E2_BIT`, and `STATUS_A1_BIT`.

## Risks
- Header mistakes propagate widely because macros, inline helpers, or structure layouts are compiled into many translation units at once.
- Heavy compile-time branching increases the risk of rarely built configuration combinations drifting out of sync.

## Test/Build Signals
- Compile-time variability is visible through `CONFIG_ARC_COMPACT_IRQ_LEVELS` and `CONFIG_TRACE_IRQFLAGS`.
- No dedicated self-test lives in this file; practical validation comes from architecture builds, boot coverage, and the subsystem paths that exercise the exported interfaces.
