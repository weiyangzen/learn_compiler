# Research: sources/linux/drivers/acpi/acpica/evmisc.c

## Purpose
`evmisc.c` contains miscellaneous event-manager helpers centered on ACPI notifications and final event teardown. It validates whether namespace objects can receive notifies, queues notify delivery asynchronously to global and local handlers, and shuts down fixed events, GPEs, and the global lock during ACPICA termination.

## Important APIs And Data Structures
- Notify eligibility: `acpi_ev_is_notify_object()`.
- Notify queueing: `acpi_ev_queue_notify_request()`.
- Async worker: internal `acpi_ev_notify_dispatch()`.
- Teardown: `acpi_ev_terminate()`.
- `union acpi_generic_state` with notify-specific fields carries queued notify work: target node, value, handler list selection, local handler head, and global handler pointer.
- Global handler arrays `acpi_gbl_global_notify[]` and attached-object notify lists are the main handler registries.

## Control Flow
`acpi_ev_is_notify_object()` is a simple type filter: only devices, processors, and thermal zones are eligible for ACPI `Notify()`.

`acpi_ev_queue_notify_request()` first enforces that filter, then determines whether the notify value belongs to the system or device handler list. It looks up the attached object on the target node, obtains the corresponding local notify-handler list if present, and short-circuits quietly when neither a global nor local handler exists. Otherwise it allocates a notify-state object, records the target node/value/handler pointers, and queues `acpi_ev_notify_dispatch()` through `acpi_os_execute()`.

`acpi_ev_notify_dispatch()` runs later in a worker context. It invokes the global notify handler first, then walks and invokes each local handler in the selected notify list, and finally frees the notify-state object.

`acpi_ev_terminate()` is the shutdown path for non-reduced-hardware builds. If events were initialized, it disables every fixed event, disables all GPEs through a GPE-list walk, removes the global-lock handler, and generally treats teardown errors as nonfatal while still logging them.

## Dependencies
- Namespace object attachment and type metadata.
- OS deferred-execution service for notify workers.
- GPE iteration and disable helpers plus fixed-event disable APIs.
- Global-lock removal from `evglock.c`.

## Integration Points
- Implicit-notify GPE dispatch in `evgpe.c` uses `acpi_ev_queue_notify_request()`.
- User-installed global and local notify handlers are invoked here.
- ACPICA subsystem shutdown relies on `acpi_ev_terminate()` to quiesce event delivery.

## Risks
- Notify dispatch is asynchronous by design; callers cannot assume handlers have run when queueing returns.
- Local and global handlers run in worker context and may themselves evaluate AML, so the queueing boundary is important for avoiding reentrancy in interrupt context.
- Shutdown tolerates failures while proceeding, which is practical but can leave hardware partially armed if lower layers fail.
- The object-type whitelist is strict; broadening it would change ACPI semantics.

## Test/Build Signals
- Debug messages expose ignored notifies, queued values, and target object metadata.
- Good tests include system versus device notify values, objects without handlers, multiple local handlers, invalid notify targets, and event teardown after initialization.
- `acpi_ev_terminate()` is compiled only when reduced hardware is not in use.
