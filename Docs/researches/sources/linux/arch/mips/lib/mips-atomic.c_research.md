# Research: sources/linux/arch/mips/lib/mips-atomic.c

## Purpose
- Implements fallback interrupt-enable/disable primitives for CPUs lacking `DI/EI` instructions.

## Important APIs/Data Structures
- Exported functions are `arch_local_irq_disable()`, `arch_local_irq_save()`, and `arch_local_irq_restore()`.

## Control Flow
- Each routine temporarily disables preemption, manipulates CP0 status register bits with inline assembly, inserts hazard barriers, and then reenables preemption.
- `arch_local_irq_save()` returns the prior flags, while `arch_local_irq_restore()` merges the saved IE bit back into a sanitized status value.

## Dependencies
- Compiled only when `CONFIG_CPU_HAS_DIEI` is not defined.
- Depends on CP0 status semantics, hazard macros, and preemption helpers.

## Integration Points
- These are foundational architecture IRQ primitives used by higher-level locking, bitops, and local critical-section code on affected CPUs.

## Risks
- IRQ-state corruption here destabilizes the entire kernel, and the file already carries CPU-erratum-aware sequencing comments that show how sensitive the path is.

## Test/Build Signals
- Correct interrupt masking behavior under load is the only meaningful runtime signal; there are no direct logs.
