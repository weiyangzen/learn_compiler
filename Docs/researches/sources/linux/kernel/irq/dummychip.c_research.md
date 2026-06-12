# Research: sources/linux/kernel/irq/dummychip.c

## Purpose
Defines generic placeholder IRQ chips for descriptors that have no real interrupt controller or that need simple no-op chip callbacks.

## Important APIs/data structures
Exports `dummy_irq_chip`; also defines `no_irq_chip`. Helpers include `ack_bad()`, `noop()`, and `noop_ret()`. Both chips set `IRQCHIP_SKIP_SET_WAKE`.

## Control flow
`no_irq_chip` uses no-op startup/shutdown/enable/disable callbacks but routes ack to `ack_bad()`, which prints descriptor diagnostics and calls `ack_bad_irq()`. `dummy_irq_chip` supplies no-op ack/mask/unmask callbacks for simple interrupt sources where callbacks must exist but no hardware operation is needed.

## Dependencies
Depends on `print_irq_desc()` from internal debug helpers, `ack_bad_irq()`, and generic `struct irq_chip` definitions.

## Integration points
`irqdesc.c` initializes descriptors with `no_irq_chip`, and generic chip unmapping resets descriptors back to it. Drivers or platform code can use `dummy_irq_chip` for simple software or placeholder IRQ sources.

## Risks
Accidentally leaving a real IRQ on `no_irq_chip` produces bad-IRQ diagnostics and no real acknowledgement. `dummy_irq_chip` hides hardware operations by design, so it is only valid where masking/acking is genuinely unnecessary or simulated.

## Test/build signals
Always part of core IRQ build. Runtime signals include bad IRQ printouts through `no_irq_chip` and successful no-op behavior for users of `dummy_irq_chip`.
