# Research: sources/linux/arch/x86/include/asm/irqflags.h

## Purpose
Implements the core x86 interrupt-flag save/restore, CLI/STI/HLT, and paravirt-aware local-IRQ control API.

## Important APIs/Data Structures
- Exported or inline routines: `native_save_fl`, `arch_irqs_disabled_flags`
- Important macros/constants: `_X86_IRQFLAGS_H_`, `SAVE_FLAGS`

## Control Flow
Callers save flags with `native_save_fl()` / `arch_local_save_flags()`, disable interrupts with `native_irq_disable()` / `arch_local_irq_disable()`, and later restore according to the saved IF bit; paravirt builds redirect selected operations through paravirtualized hooks.

## Dependencies
- Direct includes: `<asm/processor-flags.h>`, `<asm/nospec-branch.h>`, `<asm/paravirt.h>`, `<linux/types.h>`.
- Build signal from the file itself: approximately 163 lines of declarations/macros, which indicates this header is a non-trivial architecture contract.

## Integration Points
Foundational to locking, idle, entry/exit, and any code that disables or restores interrupts on x86.

## Risks
This header defines basic interrupt masking semantics. Any bug affects spinlocks, idle, and low-level critical sections across the whole architecture.

## Test/Build Signals
- Compile-time signal: this header must type-check against its direct includes and any configuration-guarded stubs or declarations it exposes.
- Runtime signal: correctness is inferred from the subsystems that include it, because the header itself mostly defines interfaces, constants, inline helpers, or data layout rather than standalone execution.
