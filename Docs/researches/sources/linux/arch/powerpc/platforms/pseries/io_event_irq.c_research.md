# Research: sources/linux/arch/powerpc/platforms/pseries/io_event_irq.c

## Purpose
This file implements the pSeries IO Event Interrupt infrastructure. It receives RTAS-delivered IO event/error notifications from `/event-sources/ibm,io-events`, decodes the IO event section from the RTAS log, and fans the event out to registered notifier-chain clients.

## Important APIs/data structures
The exported interface is `ATOMIC_NOTIFIER_HEAD(pseries_ioei_notifier_list)`. `ioei_find_event()` parses the IO event section from an `rtas_error_log`. `ioei_interrupt()` is the IRQ handler that repeatedly calls `check-exception` until no more events remain. `ioei_init()` resolves the RTAS function token and requests the event-source interrupts.

## Control flow
On init, the file resolves `RTAS_FN_CHECK_EXCEPTION`, finds the `/event-sources/ibm,io-events` node, and requests all associated interrupts through `request_event_sources_irqs()`. When an interrupt fires, the handler loops, invoking `rtas_call(check-exception, ...)` with the virq's hardware number and the RTAS IO-events selector. Each successful RTAS response is parsed for an IO event section, and if present, the event is passed to the atomic notifier chain so registered drivers can claim or ignore it.

## Dependencies
The implementation depends on RTAS, OF node lookup, IRQ mapping helpers, the atomic notifier subsystem, and the common `request_event_sources_irqs()` helper.

## Integration points
Platform or driver code that understands specific IO event scopes/types registers with `pseries_ioei_notifier_list` via `atomic_notifier_chain_register()`. This file is the central interrupt-to-notifier bridge.

## Risks
Events are processed sequentially because RTAS returns one event at a time and ordering matters. The shared notifier list means handlers must quickly reject irrelevant events and cannot assume exclusive ownership of an interrupt source. If the RTAS log format is malformed or the IO section is missing, the interrupt is still consumed but the event is effectively dropped after a warning.

## Test/build signals
`machine_subsys_initcall(pseries, ioei_init)` is the runtime hook, and `CONFIG_IO_EVENT_IRQ` controls compilation. Successful boot should log that IBM I/O event interrupts are enabled, and registered drivers should receive notifier callbacks when firmware reports matching events.
