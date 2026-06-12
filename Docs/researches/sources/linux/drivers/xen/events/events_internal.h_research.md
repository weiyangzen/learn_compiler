# Research: sources/linux/drivers/xen/events/events_internal.h

## Purpose
This header defines the private interface between the common Xen event-channel core and ABI-specific implementations such as FIFO and 2-level event channels.

## Important APIs and Data Structures
`struct evtchn_ops` is the central vtable. It provides callbacks for channel limits, port setup/removal, CPU rebinding, pending-bit manipulation, masking/unmasking, event handling, resume, and per-CPU initialization. Inline wrappers such as `xen_evtchn_max_channels()`, `xen_evtchn_port_setup()`, `clear_evtchn()`, `mask_evtchn()`, and `xen_evtchn_handle_events()` call through the global `evtchn_ops`.

## Control Flow
`events_base.c` initializes `evtchn_ops` by calling either `xen_evtchn_fifo_init()` or `xen_evtchn_2l_init()`. After that, the rest of the event core uses this header's wrappers without knowing which ABI is active. Optional callbacks such as `setup`, `remove`, `resume`, `percpu_init`, and `percpu_deinit` are guarded before invocation.

## Dependencies
The header depends on Xen event-channel port types and on the definition of `struct evtchn_loop_ctrl` in the common event core. It is included by both common and ABI-specific event-channel sources.

## Integration Points
The ABI implementations provide an `evtchn_ops` instance. The common core supplies `handle_irq_for_port()` and consumes the vtable. CPU hotplug, suspend/resume, IRQ masking, and channel rebinding all pass through this interface.

## Risks
The global `evtchn_ops` must be initialized before any inline wrapper is used. ABI implementations are expected to provide mandatory callbacks such as `max_channels`, `nr_channels`, `bind_to_cpu`, pending operations, masks, and `handle_events`; missing mandatory callbacks would fail at runtime rather than compile time.

## Test and Build Signals
Build signals include all event-channel implementation files agreeing on the `evtchn_ops` signature. Runtime signals include successful FIFO and 2-level ABI selection, valid maximum/channel counts, and no null callback faults during IRQ init, CPU hotplug, or resume.
