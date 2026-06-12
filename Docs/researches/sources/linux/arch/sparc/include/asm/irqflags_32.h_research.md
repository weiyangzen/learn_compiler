# Research: sources/linux/arch/sparc/include/asm/irqflags_32.h

## Purpose
Implements SPARC32 interrupt flag save/restore/disable inspection semantics on top of the PSR register and arch-specific external helpers.

## Important APIs/Data Structures
- Declarations: `arch_local_irq_restore`, `arch_local_irq_save`, `arch_local_irq_enable`.
- Inline helpers: `arch_local_save_flags`, `arch_local_irq_disable`, `arch_irqs_disabled_flags`, `arch_irqs_disabled`.
- Uses `PSR_PIL` from `asm/psr.h`.

## Control Flow
`arch_local_save_flags()` reads `%psr`, disable is implemented through the save helper, and disabled-state checks inspect the PIL bits in the saved flags. Restore and enable are delegated to platform code elsewhere.

## Dependencies
- Includes Linux types and SPARC PSR definitions.

## Integration Points
Generic interrupt masking code and locking primitives on SPARC32 use these hooks.

## Risks
The inline disable path assumes `arch_local_irq_save()` performs the real mask transition. Any mismatch between PSR interpretation and the out-of-line helpers would break spinlock/IRQ invariants.

## Test/Build Signals
Build signal is successful low-level interrupt code compilation. Runtime signals are correct interrupt masking around spinlocks and entry/exit paths.
