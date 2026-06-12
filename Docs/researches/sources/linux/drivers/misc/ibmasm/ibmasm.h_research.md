# Research: sources/linux/drivers/misc/ibmasm/ibmasm.h

## Purpose
Central header for the IBM ASM service processor driver. It defines driver metadata, shared state structures, command/event/heartbeat data types, debug helpers, and cross-file function prototypes.

## Important APIs/Data Structures
Key structures are `struct command`, `struct ibmasm_event`, `struct event_buffer`, `struct event_reader`, `struct reverse_heartbeat`, `struct ibmasm_remote`, and `struct service_processor`. Constants define command statuses, command timeouts, maximum buffer sizes, event limits, OS state values, and VPD strings. Inline helpers manage timestamps and command krefs.

## Control Flow
Inline `command_put()` takes the service-processor spinlock, drops a kref, and invokes `ibmasm_free_command()` at zero. `command_get()` increments the kref. Optional UART functions compile as real prototypes when `CONFIG_SERIAL_8250` is enabled or no-op macros otherwise.

## Dependencies
Includes Linux kernel, list, wait queue, spinlock, kref, device, input, interrupt, time, and module headers.

## Integration Points
Included by every IBM ASM C file in this subset. `struct service_processor` is the common object passed from PCI probe to command handling, event buffering, ibmasmfs, remote input, low-level IRQ handling, heartbeat, reverse heartbeat, and UART registration.

## Risks
Because the shared service-processor object owns many subsystems, lifetime ordering in probe/remove is critical. The kref helper locks around `kref_put()`, so free callbacks must be compatible with that locking. Global debug output depends on `ibmasm_debug`.

## Test/Build Signals
Compile signals include all IBM ASM objects resolving prototypes. Runtime signals include consistent driver metadata logs, safe command reference drops, initialized event/heartbeat/remote state, and optional UART behavior matching serial configuration.
