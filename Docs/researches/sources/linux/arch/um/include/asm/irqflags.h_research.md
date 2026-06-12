# Research: sources/linux/arch/um/include/asm/irqflags.h

## Purpose
- Supplies UML-specific architecture glue for `irqflags.h`, overriding or augmenting the generic Linux asm contract where UML needs custom behavior.

## Important APIs/Data Structures
- Primary callable surface includes `arch_local_save_flags`, `arch_local_irq_restore`, `arch_local_irq_enable`, `arch_local_irq_disable`, `um_get_signals`, `um_set_signals`, `block_signals`, `unblock_signals`.
- Important constants/macros include `arch_local_save_flags`, `arch_local_irq_restore`, `arch_local_irq_enable`, `arch_local_irq_disable`, `ARCH_IRQ_DISABLED`.

## Control Flow
- This header has no standalone runtime path; consumers either expand its macros/inlines at compile time or link against the extern declarations it advertises.
- Call sites most often enter through helpers such as `arch_local_save_flags`, `arch_local_irq_restore`, `arch_local_irq_enable`, `arch_local_irq_disable`, with all execution happening in the including compilation unit.
- Preprocessor inclusion of `asm-generic/irqflags.h` shapes the active definitions before any caller compiles.

## Dependencies
- It directly includes `asm-generic/irqflags.h`, which indicates whether it depends mainly on generic kernel helpers, UML shared glue, or host-side wrappers.
- Most dependencies are architecture glue points: generic asm headers provide defaults, and this file narrows them for UML where needed.

## Integration Points
- Integration happens implicitly whenever generic kernel code includes the UML asm directory and picks up these overrides instead of another architecture's behavior.

## Risks
- Interrupt and event ordering matter; races around pending state, suspension, or asynchronous wakeups would likely manifest as lost or duplicated work.

## Test/Build Signals
- There are no self-tests in the header itself; successful compilation of its includers is the main signal that its contract is still valid.
