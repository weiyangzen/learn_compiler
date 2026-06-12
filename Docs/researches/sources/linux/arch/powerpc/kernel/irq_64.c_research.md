# Research: sources/linux/arch/powerpc/kernel/irq_64.c

## Purpose
This file implements 64-bit PowerPC soft-masked interrupt replay, interrupt enable/restore semantics, idle-entry interrupt preparation, and wakeup-reason translation for Book3S systems.

## Important APIs/data structures
- Replay helpers: `__replay_soft_interrupts`, `replay_soft_interrupts`, `replay_soft_interrupts_irqrestore`.
- IRQ restore path: `arch_local_irq_restore`.
- Idle helpers: `prep_irq_for_idle`, `prep_irq_for_idle_irqsoff`, `irq_set_pending_from_srr1`, `replay_system_reset`.
- Utility: `force_external_irq_replay`, `next_interrupt`, `irq_happened_test_and_clear`.
- Global policy: `distribute_irqs`, `setup_noirqdistrib`.
- Key PACA flags: `PACA_IRQ_HARD_DIS`, `PACA_IRQ_REPLAYING`, `PACA_IRQ_HMI`, `PACA_IRQ_DEC`, `PACA_IRQ_EE`, `PACA_IRQ_DBELL`, `PACA_IRQ_PMI`.

## Control flow
- `arch_local_irq_restore(0)` attempts an atomic soft-unmask via a restartable sequence. If nothing is pending, it simply enables soft interrupts and returns.
- If pending bits exist, it ensures hard interrupts are disabled, enters IRQ context, replays pending interrupt classes in priority order through `__replay_soft_interrupts`, exits IRQ context, and retries if softirq processing re-enabled interrupts and accumulated new pending work.
- `__replay_soft_interrupts` synthesizes a minimal `pt_regs`, marks replay in progress, optionally forces PS3 HV interaction, and then replays HMI, decrementer, external IRQ, doorbell, and PMI handlers in order.
- `prep_irq_for_idle` and `prep_irq_for_idle_irqsoff` hard-disable interrupts before idle, reject idle entry if any lazy IRQ is pending, and sanitize PACA soft/hard state for idle sequences that re-enable interrupts as a side effect.
- `irq_set_pending_from_srr1` decodes idle wakeup reasons from `SRR1` into the appropriate PACA pending-bit, with special early handling for system-reset wakeups and doorbell message clearing.
- `force_external_irq_replay` manually marks an external interrupt pending for later replay once interrupts are restored.

## Dependencies
- PACA layout and irq state conventions from `asm/paca.h`, `asm/hw_irq.h`.
- Low-level handlers such as `handle_hmi_exception`, `timer_interrupt`, `do_IRQ`, `doorbell_exception`, `performance_monitor_exception`, `system_reset_exception`.
- Optional PS3 firmware and KUAP support.

## Integration points
- Closely coupled with `interrupt.c` and `interrupt_64.S`, which rely on the PACA soft-mask protocol and restart behavior.
- Used by idle code to prepare or decode interrupt-driven wakeups.
- Exported helpers are used elsewhere in the architecture for forced replay and system-reset wake handling.

## Risks
- The restartable soft-unmask protocol is subtle and concurrency-heavy; mistakes can lose pending interrupts or replay them out of order.
- Replay logic intentionally enters nested IRQ context and interacts with softirq processing, making recursion and state accounting easy to mishandle.
- Idle wakeup decoding assumes a stable mapping from `SRR1` reason bits to interrupt classes.

## Test/build signals
- Build variations include `CONFIG_PPC_BOOK3S`, `CONFIG_PPC_KUAP`, `CONFIG_PPC_DOORBELL`, `CONFIG_PPC_IRQ_SOFT_MASK_DEBUG`.
- Runtime validation requires stress on interrupt enable/disable, idle wakeups, softirq replay, and special cases like HMI/doorbell/system reset.
- No explicit tests are present here.
