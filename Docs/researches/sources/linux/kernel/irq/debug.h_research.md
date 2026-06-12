# Research: sources/linux/kernel/irq/debug.h

## Purpose
Provides a small ratelimited descriptor dump helper for diagnosing bad or unexpected IRQs in core IRQ code.

## Important APIs/data structures
Defines macros `___P`, `___PS`, and `___PD` locally inside the header and the inline function `print_irq_desc(unsigned int irq, struct irq_desc *desc)`. It reads descriptor fields such as depth, counts, handler, chip, action, status flags, and internal state flags.

## Control flow
`print_irq_desc()` first checks a static ratelimit allowing five messages per five seconds. It prints the IRQ number, descriptor pointer, depth, handled/unhandled counters, handler symbol, chip pointer, action pointer and action handler when present, then prints selected public status and internal state bits.

## Dependencies
Depends on `struct irq_desc`, printk, ratelimit state, IRQ status macros, and internal state macros from `internals.h`.

## Integration points
Included only from `kernel/irq/internals.h`; used by `handle_bad_irq()` and dummy bad-ack logic to provide diagnostics without exporting internals outside the IRQ core.

## Risks
Being a header with inline implementation means it must only be included where all internal IRQ symbols are available. The FIXME `___PD` macro is a no-op, so some historical fields are not printed. Ratelimiting can hide repeated failures after the burst.

## Test/build signals
Build signal is successful inclusion through `internals.h`. Runtime signal is ratelimited diagnostic output when a bad IRQ path invokes `print_irq_desc()`.
