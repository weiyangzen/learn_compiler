# Research: sources/linux/kernel/irq/resend.c

## Purpose
`resend.c` implements generic interrupt replay/retrigger support for pending edge-triggered interrupts and optional debug injection. It tries hardware retrigger first and falls back to software resend through a tasklet when enabled.

## Important APIs/Data Structures
- `check_irq_resend()` is the central resend decision point.
- Software resend state under `CONFIG_HARDIRQS_SW_RESEND` includes `irq_resend_list`, `irq_resend_lock`, `resend_tasklet`, per-descriptor `resend_node`, `irq_resend_init()`, and `clear_irq_resend()`.
- Hardware retrigger uses chip `irq_retrigger` or hierarchy retrigger through `irq_chip_retrigger_hierarchy()`.
- Optional injection API `irq_inject_interrupt()` is built under `CONFIG_GENERIC_IRQ_INJECTION`.

## Control Flow
`check_irq_resend()` runs with interrupts disabled and `desc->lock` held. It refuses level-triggered interrupts because hardware should reassert them, rejects already replaying interrupts, and returns if no pending replay is needed. It clears `IRQS_PENDING`, attempts chip retrigger, falls back to `irq_sw_resend()`, and marks `IRQS_REPLAY` on success. Software resend validates that the interrupt can be injected outside hard IRQ context, redirects nested threaded interrupts to their parent if possible, queues the descriptor on a protected hlist, and schedules a tasklet that invokes `desc->handle_irq(desc)` for queued entries. Injection first tries chip pending-state injection and then falls back to resend on active non-NMI descriptors.

## Dependencies
The file depends on IRQ descriptor internals, irqchip retrigger/state callbacks, tasklets, raw spinlocks, hlist nodes, nested-thread settings, and optional hierarchy retrigger support. It also uses `irq_set_irqchip_state()` from the management layer for debug injection.

## Integration Points
Flow handlers and startup paths call `check_irq_resend()` when an interrupt was pending while disabled or when replay is requested. Descriptor allocation initializes resend nodes. Debug or test code can use `irq_inject_interrupt()` where configured. Nested threaded IRQs integrate by replaying the parent interrupt when a direct software resend would be unsafe.

## Risks
Software resend is not allowed for interrupts that enforce hard IRQ context; ignoring that would call handlers from the wrong context. Level interrupts are deliberately not replayed, so incorrect trigger classification can lose or duplicate interrupts. The tasklet calls the descriptor flow handler asynchronously, requiring descriptor lifetime and resend-node cleanup to be correct. Injection is explicitly risky for vector migration on some architectures.

## Test/Build Signals
Build coverage depends on `CONFIG_HARDIRQS_SW_RESEND`, `CONFIG_IRQ_DOMAIN_HIERARCHY`, and `CONFIG_GENERIC_IRQ_INJECTION`. Runtime signals include successful replay of pending edge interrupts after re-enable, no stuck `IRQS_REPLAY` state, empty resend lists after descriptor teardown, and expected failure codes when injecting inactive, NMI, level, or non-retriggerable interrupts.
