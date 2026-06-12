# Research: sources/linux/arch/powerpc/platforms/powernv/opal-irqchip.c

## Purpose
`opal-irqchip.c` turns OPAL firmware event bits into Linux IRQs. It provides the irq domain, top-level OPAL interrupt handler, event masking, and a poller wakeup path used by the PowerNV OPAL event thread.

## Important APIs/Data Structures
- `struct opal_event_irqchip`: stores the Linux `irq_chip`, event `irq_domain`, and a software mask of enabled OPAL event bits.
- `opal_handle_events()`: drains pending OPAL events by repeatedly calling `generic_handle_domain_irq()`.
- `opal_event_request()`: legacy helper that maps an OPAL event number to a Linux virq.
- `opal_interrupt()`: top-level IRQ handler for OPAL-reserved interrupt lines; calls `opal_handle_interrupt()` and records outstanding events.
- `last_outstanding_events`, `opal_irqs`, `opal_irq_count`: global state for interrupt delivery and shutdown.

## Control Flow
- `opal_event_init()` runs at `machine_arch_initcall(powernv, ...)`.
- It finds `/ibm,opal`, creates an IRQ domain for up to 64 OPAL event bits, then reads either modern `interrupts` or legacy `opal-interrupts` properties.
- For each reserved interrupt resource it installs `request_irq(..., opal_interrupt, ...)`.
- `opal_interrupt()` stores the event bitmask returned by firmware and wakes the OPAL poller thread if anything is pending.
- `opal_handle_events()` then iterates set bits, dispatches them through the domain, clears the cached mask, polls OPAL again, and repeats until empty.
- `opal_event_shutdown()` frees or disables those reserved IRQs during platform shutdown.

## Dependencies
- Linux IRQ core, irq domains, OF IRQ parsing, kthread wakeups.
- OPAL firmware calls `opal_handle_interrupt()` and `opal_poll_events()`.
- `opal_wake_poller()` and `opal_have_pending_events()` tie into the poller thread defined in `opal.c`.

## Integration Points
- Consumers can either use OF IRQ mapping against the `ibm,opal-event` domain or the legacy `opal_event_request()` helper.
- `opal.c` depends on this layer for `OPAL_EVENT_MSG_PENDING` delivery.
- Shutdown is invoked from `opal_shutdown()` in `opal.c`.

## Risks
- Event masking is software-only; misordered updates can delay handling until the poller wakes again.
- Legacy/new-style interrupt property fallback increases compatibility but also increases complexity.
- `opal_handle_events()` manually enters/exits IRQ context around `generic_handle_domain_irq()`, so incorrect nesting would be hard to debug.
- Event bits are level-like and re-fired until firmware state is cleared, so consumers must fully service their condition.

## Test/Build Signals
- Built into the PowerNV machine init path via `machine_arch_initcall`.
- Runtime evidence includes successful IRQ requests, working virq mapping through `opal_event_request()`, and no warnings about missing `/ibm,opal` or failed domain creation.
