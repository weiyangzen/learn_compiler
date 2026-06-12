# Research: sources/linux/arch/loongarch/include/asm/irq_work.h

## Purpose
Defines the LoongArch-side contract for IRQ work interrupt capability probe. The file comment highlights _asm_loongarch_irq_work_h.

## Important APIs/Data Structures
- functions/hooks: arch_irq_work_has_interrupt, IS_ENABLED

## Control Flow
Control flow is mostly inline or deferred through helper declarations such as arch_irq_work_has_interrupt, IS_ENABLED. The header defines the sequencing rules and leaves the heavyweight implementation to architecture C or assembly code.

## Dependencies
- configuration toggles referenced directly: CONFIG_SMP

## Integration Points
Integrated by the interrupt and exception entry code, where the saved register frame, local IRQ state, vector dispatch, and deferred IRQ work all need a shared architecture vocabulary.

## Risks
This header is reused widely enough that a local-looking change can ripple into many call sites. The main risk is ABI drift between the declared contract here and the architecture code that implements it.

## Test/Build Signals
Build coverage depends on configuration such as CONFIG_SMP. The practical signal is that LoongArch kernels compile cleanly with those options on and the related runtime path executes without architecture-specific warnings.
