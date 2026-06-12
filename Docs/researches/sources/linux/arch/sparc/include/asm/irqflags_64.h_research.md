# Research: sources/linux/arch/sparc/include/asm/irqflags_64.h

## Purpose
Implements SPARC64 local interrupt masking through `%pil` register manipulation.

## Important APIs/Data Structures
- Inline hooks: `arch_local_save_flags`, `arch_local_irq_restore`, `arch_local_irq_disable`, `arch_local_irq_enable`, `arch_irqs_disabled_flags`, `arch_irqs_disabled`, and `arch_local_irq_save`.
- Uses `PIL_NORMAL_MAX` and `PIL_NMI`.

## Control Flow
The helpers read or write `%pil` directly with privileged register instructions. `arch_local_irq_save()` preserves existing NMI state by OR-ing in `PIL_NORMAL_MAX` instead of blindly overwriting the register.

## Dependencies
- Includes `asm/pil.h`.
- Consumed by generic Linux IRQ and locking code.

## Integration Points
All SPARC64 local interrupt masking, especially spinlock and scheduler critical sections, depend on these semantics.

## Risks
The NMI-preservation logic is subtle and critical. Any change that incorrectly collapses `PIL_NMI` into normal masking levels would break watchdog/debug behavior.

## Test/Build Signals
Build signal is successful inclusion in low-level kernel headers. Runtime signals are correct interrupt masking while preserving NMI paths.
