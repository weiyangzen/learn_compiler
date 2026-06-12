# Research: sources/linux/drivers/xen/events/Makefile

## Purpose
This Makefile builds the Xen event channel subsystem objects under `drivers/xen/events`.

## Important APIs/data structures
It creates the built-in `events.o` object and composes it from `events_base.o`, `events_2l.o`, and `events_fifo.o`.

## Control flow
There is no runtime control flow. Kbuild links the listed event-channel implementation files into the Xen events object.

## Dependencies
It depends on the parent `drivers/xen/Makefile` adding `events/` to `obj-y` and on the event subsystem source files sharing internal headers and symbols.

## Integration points
The resulting object provides Xen event-channel operations used by IRQ, xenbus, grant, timer, and other Xen subsystems.

## Risks
Omitting either ABI implementation would remove support for a hypervisor event-channel mode. Because this is always built when the parent events directory is included, source files must remain architecture/config safe internally.

## Test/build signals
Build should verify that `events_base.o`, `events_2l.o`, and `events_fifo.o` link together without duplicate or missing `evtchn_ops` symbols. Runtime smoke tests should boot Xen guests using both 2-level and FIFO event ABIs.
