# Research: sources/linux/arch/arc/include/asm/irqflags-arcv2.h

## Purpose
Declares the ARC architecture interface built around `arch_local_irq_save`, `arch_local_irq_restore`, `STATUS_AD_BIT`, and `STATUS_IE_BIT`.

## Important APIs/Data Structures
- Inline or declared helpers such as `arch_local_irq_save`, `arch_local_irq_restore`, `arch_local_irq_enable`, `arch_local_irq_disable`, and `arch_local_save_flags`: entry points consumed by ARC low-level code.
- Macros/constants such as `STATUS_AD_BIT`, `STATUS_IE_BIT`, `STATUS_AD_MASK`, `STATUS_IE_MASK`, `CLRI_STATUS_IE_BIT`, and `CLRI_STATUS_E_MASK`: compile-time contract exported by this header.
- Included headers `asm/arcregs.h`: upstream contracts this header extends or wraps.

## Control Flow
This header is controlled primarily at compile time. Preprocessor conditionals such as `CONFIG_ARC_USE_UNALIGNED_MEM_ACCESS` and `CONFIG_TRACE_IRQFLAGS` select which macros, structures, or helper declarations become visible to the including translation unit.

## Dependencies
- Header dependencies: `asm/arcregs.h`.
- Configuration coupling: `CONFIG_ARC_USE_UNALIGNED_MEM_ACCESS` and `CONFIG_TRACE_IRQFLAGS`.

## Integration Points
This header integrates by defining the compile-time contract used by includers through `arch_local_irq_save`, `arch_local_irq_restore`, `arch_local_irq_enable`, `STATUS_AD_BIT`, `STATUS_IE_BIT`, and `STATUS_AD_MASK`.

## Risks
- Header mistakes propagate widely because macros, inline helpers, or structure layouts are compiled into many translation units at once.
- Heavy compile-time branching increases the risk of rarely built configuration combinations drifting out of sync.

## Test/Build Signals
- Compile-time variability is visible through `CONFIG_ARC_USE_UNALIGNED_MEM_ACCESS` and `CONFIG_TRACE_IRQFLAGS`.
- No dedicated self-test lives in this file; practical validation comes from architecture builds, boot coverage, and the subsystem paths that exercise the exported interfaces.
