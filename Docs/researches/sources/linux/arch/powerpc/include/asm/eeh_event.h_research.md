# Research: sources/linux/arch/powerpc/include/asm/eeh_event.h

## Purpose
Declares the queued event representation and event-handling entry points for EEH recovery work.

## Important APIs/data structures
`struct eeh_event` holds a `list_head` link and the affected `struct eeh_pe *`. The control-plane functions are `eeh_event_init()`, `eeh_send_failure_event()`, `__eeh_send_failure_event()`, `eeh_remove_event()`, `eeh_handle_normal_event()`, and `eeh_handle_special_event()`.

## Control flow
Callers enqueue PE failure events, optionally remove queued work, and dispatch either normal or special recovery handling through the declared helpers. The actual queue implementation lives elsewhere; this header defines the event token and its entry points.

## Dependencies
Kernel-only header; relies on `list_head` and `struct eeh_pe` being visible through includers.

## Integration points
Used by the EEH subsystem to decouple failure detection from asynchronous recovery processing.

## Risks
Because events reference live PEs, removal and forced handling must be synchronized with hotplug and PE teardown to avoid stale pointers.

## Test/build signals
Build signals are EEH recovery code linking cleanly. Runtime confidence comes from correct event queueing, de-duplication/removal, and recovery worker behavior during PCI errors.
