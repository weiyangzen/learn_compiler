# Research: sources/linux/arch/parisc/include/asm/hardirq.h

## Purpose
Defines PARISC hardirq accounting hooks and per-CPU interrupt state declarations.

## Important APIs/Data Structures
Primary exported declarations: `DECLARE_PER_CPU_SHARED_ALIGNED`. Important macros/constants: `inc_irq_stat`, `ack_bad_irq`.

## Control Flow
The header feeds low-level interrupt entry/exit code and generic IRQ accounting paths rather than implementing a standalone algorithm.

## Dependencies
Direct include dependencies: `linux/cache.h`, `linux/threads.h`, `linux/irq.h`. Behavior/layout depends on config guards such as `CONFIG_SMP`.

## Integration Points
Used by interrupt handlers, generic hardirq accounting, and per-CPU statistics code.

## Risks
Mismatched irq-state layout causes corrupt interrupt accounting and can destabilize nested interrupt handling.

## Test/Build Signals
Signals are correct build of IRQ code and sane interrupt statistics during boot and device activity.
