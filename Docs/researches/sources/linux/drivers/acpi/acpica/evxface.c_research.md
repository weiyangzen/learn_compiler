# Research: sources/linux/drivers/acpi/acpica/evxface.c

## Purpose
`evxface.c` exposes the main external ACPICA event-management APIs. It lets callers register and remove notify handlers, SCI handlers, fixed-event handlers, global event callbacks, GPE handlers, and the ACPI global lock interface, while enforcing ACPICA namespace/event locking and registration rules.

## Important APIs and data structures
- Notify APIs: `acpi_install_notify_handler()`, `acpi_remove_notify_handler()`.
- SCI APIs: `acpi_install_sci_handler()`, `acpi_remove_sci_handler()`.
- Fixed/global event APIs: `acpi_install_global_event_handler()`, `acpi_install_fixed_event_handler()`, `acpi_remove_fixed_event_handler()`.
- GPE APIs: `acpi_install_gpe_handler()`, `acpi_install_gpe_raw_handler()`, `acpi_remove_gpe_handler()`.
- Global lock APIs: `acpi_acquire_global_lock()`, `acpi_release_global_lock()`.
- Internal helper: `acpi_ev_install_gpe_handler()`.
- Key structures/globals: `struct acpi_namespace_node`, notify lists in `common_notify.notify_list[]`, `struct acpi_sci_handler_info`, `struct acpi_gpe_handler_info`, `acpi_gbl_global_notify[]`, `acpi_gbl_fixed_event_handlers[]`, `acpi_gbl_global_event_handler`, `acpi_gbl_global_lock_mutex`.

## Control flow
Notify installation distinguishes the root object from ordinary namespace objects. Root installs into `acpi_gbl_global_notify[]`; other objects must pass `acpi_ev_is_notify_object()`, may lazily get an attached operand object, and receive linked-list handler objects per notify type. Removal mirrors that logic and calls `acpi_os_wait_events_complete()` after unlinking so deferred notifications finish before references are dropped.

SCI and fixed-event registration paths validate inputs, take `ACPI_MTX_EVENTS`, then manipulate global tables or lists. Fixed-event installation clears the event and enables hardware only after the handler is stored; removal disables hardware before unregistering the handler.

GPE handler installation allocates a `struct acpi_gpe_handler_info`, locks the GPE tables, resolves `struct acpi_gpe_event_info`, preserves any original method/notify dispatch metadata, optionally disables auto-enabled method-backed GPEs, then rewrites dispatch flags to handler or raw-handler mode. Removal restores the original dispatch method, optionally re-enables the previous method-backed GPE, waits for deferred event work to quiesce, and frees the handler object.

Global lock acquisition enters the interpreter, delegates to `acpi_ex_acquire_mutex_object()` against `acpi_gbl_global_lock_mutex`, and returns `acpi_gbl_global_lock_handle`.

## Dependencies
- Namespace services from `acnamesp.h`.
- Event core and GPE machinery from `acevents.h`.
- Interpreter mutex/globallock helpers from `acinterp.h`.
- OS completion barrier via `acpi_os_wait_events_complete()`.

## Integration points
- `evsci.c` consumes the SCI handler list built here.
- `evxfevnt.c` is used by fixed-event registration to clear/enable/disable event hardware.
- `exmutex.c` backs the external global-lock entry points.
- GPE event state is shared with `evxfgpe.c` and lower-level `acpi_ev_*` helpers.

## Risks
- Registration/unregistration is lock-sensitive and mixes namespace mutexes, event mutexes, spinlocks, and deferred work completion.
- Removing notify or GPE handlers too early would create use-after-free risk, which is why the file explicitly waits for pending event work to finish.
- GPE handler replacement changes dispatch semantics in-place; incorrect restoration would strand firmware `_Lxx/_Exx` methods or notify paths.

## Test/build signals
- Large parts are under `!ACPI_REDUCED_HARDWARE`; the exception-handler export is additionally behind `ACPI_FUTURE_USAGE`.
- Strong signals include duplicate-registration rejection, correct handler removal after deferred work drains, and fixed-event/GPE enable transitions succeeding through the exported APIs.
