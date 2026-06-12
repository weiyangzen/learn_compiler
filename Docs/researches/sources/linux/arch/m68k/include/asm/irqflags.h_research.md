# Research: sources/linux/arch/m68k/include/asm/irqflags.h

## Purpose
Implements the low-level interrupt enable, disable, save, and restore primitives for m68k CPUs.

## Important APIs/Data Structures
- Provides `arch_local_save_flags()`, `arch_local_irq_disable()`, `arch_local_irq_enable()`, `arch_local_irq_save()`, `arch_local_irq_restore()`, `arch_irqs_disabled_flags()`, and `arch_irqs_disabled()`.

## Control Flow
- Reads or writes the processor status register directly through inline assembly.
- Uses separate enable/disable sequences for ColdFire and, on MMU systems, special-case behavior for Q40 and nested hardirq state.

## Dependencies
- Includes `linux/types.h`, `linux/preempt.h`, `asm/thread_info.h`, and `asm/entry.h`.
- Depends on macros such as `ALLOWINT`, `MACH_IS_ATARI`, `MACH_IS_Q40`, and `hardirq_count()`.

## Integration Points
- Forms the architecture backend for Linux generic IRQ flag manipulation, spinlocks, and preemption-sensitive code.

## Risks
- Direct SR manipulation is correctness-critical; any bitmask mistake can leave interrupts permanently masked or re-enable them too early.
- The Atari-specific flag interpretation shows that platform quirks leak into generic-looking APIs.

## Test/Build Signals
- Build signal is successful inline-asm assembly on classic and ColdFire toolchains.
- Runtime checks should include interrupt nesting, spinlock save/restore pairs, and platform-specific cases like Atari HSYNC handling.
