# Research: sources/linux/arch/powerpc/platforms/pseries/event_sources.c

## Purpose
This file is a small helper for wiring interrupt lines described under pSeries `/event-sources` device-tree nodes into a shared handler.

## Important APIs/data structures
The only API is `request_event_sources_irqs(struct device_node *np, irq_handler_t handler, const char *name)`. It iterates up to 16 interrupt specifiers from a device-tree node and requests each Linux virq.

## Control flow
The helper loops over interrupt indices 0 through 15, calls `of_irq_get()` for each, stops when there are no more entries, warns if a zero virq was returned, and otherwise calls `request_irq()` with the provided handler and name. A request failure aborts the loop immediately.

## Dependencies
It depends on OF IRQ parsing and the generic interrupt subsystem. The declaration is shared through `pseries.h`.

## Integration points
`io_event_irq.c` uses this helper to bind the `/event-sources/ibm,io-events` interrupts, and other pSeries event-source consumers can reuse it for the same pattern.

## Risks
The helper does no rollback if requesting a later interrupt fails after earlier ones succeeded, so callers must tolerate partial registration. The hard limit of 16 interrupt specifiers is an implementation assumption. Returning immediately on the first negative `of_irq_get()` also assumes interrupt entries are densely packed.

## Test/build signals
There is no standalone initcall; validation happens through consumers such as `io_event_irq.c`. Success is reflected by requested interrupt lines for the relevant `/event-sources` node and absence of warning messages during boot.
