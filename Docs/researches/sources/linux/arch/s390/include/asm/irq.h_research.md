# Research: sources/linux/arch/s390/include/asm/irq.h

## Purpose
Defines s390 interrupt classes, external interruption codes, per-CPU IRQ statistics, and the registration interface for external interrupts and IRQ subclasses.

## Important APIs/data structures
Important items are `enum interruption_class`, `struct irq_stat`, `inc_irq_stat()`, `struct ext_code`, `ext_int_handler_t`, `register_external_irq()`, `unregister_external_irq()`, `irq_subclass_register()`, and `irq_subclass_unregister()`. It also publishes many architecture-specific external interrupt codes such as `EXT_IRQ_CLK_COMP` and `EXT_IRQ_EXTERNAL_CALL`.

## Control flow
The file supports a flow where low-level entry code classifies interrupts into architectural buckets, bumps the matching per-CPU counter, and dispatches selected external-interrupt codes to registered handlers. IRQ subclasses then feed control-register mask management through caller-side logic.

## Dependencies
Depends on generic hardirq/percpu infrastructure and on control-register bit definitions from `asm/ctlreg.h`.

## Integration points
Used by interrupt entry code, external interrupt registration subsystems, low-level timers/service-signal handlers, and any code maintaining control-register subclass masks.

## Risks
This header is central to interrupt taxonomy. Renumbering classes, mislabeling external codes, or mismanaging subclass masks would distort accounting or break dispatch for clock, timer, service, or machine interface events.

## Test/build signals
Signals come from successful boot and interrupt delivery across timers, service signals, I/O, and external calls. Runtime counter movement in `/proc/interrupts`-style observability would also validate the `irq_stat` mapping indirectly.
