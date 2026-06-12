# Research: sources/linux/include/xen/events.h

## Purpose
This header declares Linux-side Xen event-channel to IRQ binding APIs, notification helpers, polling helpers, callback setup, and physical IRQ/MSI integration.

## Important APIs/Data Structures
APIs bind event channels, VIRQs, IPIs, interdomain channels, PIRQs, and MSI PIRQs to Linux IRQs and handlers. Late-EOI variants and `xen_irq_lateeoi` support deferred acknowledgement, with `XEN_EOI_FLAG_SPURIOUS` for spurious events. Other APIs manage event-channel references, send IPIs, rebind IRQs, notify remote endpoints, resume IRQ state, poll pending IRQs, map IRQs to event channels, set callback vectors, initialize IRQs, and close event channels. Priority constants map to FIFO event-channel priorities, and `xen_fifo_events` advertises FIFO ABI use.

## Control Flow
Drivers bind a Xen event source to a Linux IRQ, install a handler, receive upcalls through `xen_evtchn_do_upcall`, optionally send late EOI, and unbind when done. `notify_remote_via_evtchn` builds an `evtchn_send` and calls `HYPERVISOR_event_channel_op(EVTCHNOP_send, ...)`; `xen_evtchn_close` similarly calls the close operation and BUGs on failure.

## Dependencies
The header includes Linux interrupt/IRQ headers, optional MSI headers, Xen public event-channel definitions, and architecture hypercall/event headers. It references `struct xenbus_device`, `struct pci_dev`, and `struct msi_desc`.

## Integration Points
It is central to Xen frontend/backend drivers, xenbus devices, virtual interrupts, IPIs, physical IRQ passthrough, MSI binding, resume handling, and event delivery from the hypervisor.

## Risks
Event-channel lifetimes must match IRQ lifetimes or stale ports can notify freed handlers. Late EOI must be paired with late-EOI bindings. `xen_evtchn_close` BUGs on hypercall failure, so callers should avoid invalid ports. FIFO priorities must stay within the declared range.

## Test/Build Signals
Build signals include compiling with and without `CONFIG_PCI_MSI`. Runtime signals include successful event binding/unbinding, remote notifications being delivered, pending polling behavior, IRQ resume after suspend/migration, and correct FIFO priority handling when enabled.
