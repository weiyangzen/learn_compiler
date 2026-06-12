# Research: sources/linux/include/linux/serio.h

## Purpose
`serio.h` defines the serio bus interface used by serial input devices, including PS/2 style controllers and devices. It provides the port and driver data structures, registration APIs, interrupt delivery entry points, driver-data helpers, and locking helpers for protecting port state against interrupt handlers.

## Important APIs/data structures
- `struct serio` represents a serio port. It includes identifying strings, firmware ID, device ID, callback hooks (`write`, `open`, `close`, `start`, `stop`), hierarchy links, lock state, current driver pointer, device embedding, and an optional shared PS/2 command mutex.
- `struct serio_driver` describes a driver with an ID table and callbacks for write wakeup, interrupt handling, connect/reconnect paths, disconnect, and cleanup.
- Registration functions include `serio_register_port()`, `serio_unregister_port()`, `serio_register_driver()`, `serio_unregister_driver()`, and `module_serio_driver()`.
- Data and synchronization helpers include `serio_get_drvdata()`, `serio_set_drvdata()`, `serio_pause_rx()`, `serio_continue_rx()`, and the `DEFINE_GUARD(serio_pause_rx, ...)` guard.

## Control flow
A port provider initializes `struct serio`, registers it, and implements low-level I/O callbacks. The serio core matches it to a `serio_driver`, calls `connect()`, and lets the driver open the port. Incoming bytes enter through `serio_interrupt()`, which dispatches to the bound driver's interrupt callback. Reconnect, rescan, disconnect, and unregister APIs handle topology and hotplug changes.

## Dependencies
The header depends on cleanup guards, types, interrupt return types, lists, spinlocks, mutexes, devices, module device tables, and UAPI serio constants. It exposes `serio_bus` as a `struct bus_type`.

## Integration points
Serio integrates with the Linux driver model through embedded `struct device` and `struct device_driver`. Input, PS/2, and controller drivers bind through the serio bus. The hierarchy fields allow parent/child serio ports, and `ps2_cmd_mutex` coordinates hardware shared by multiple ports.

## Risks
`serio->drv` may be accessed from interrupt handlers, so updates must use both `drv_mutex` and `lock` as documented. `serio_pause_rx()` disables local IRQs through the spinlock path; misuse can lengthen interrupt-off sections. Returning `-1` from `serio_write()` when no write callback exists is a minimal error convention that callers must handle.

## Test/build signals
Build signals include serio bus users compiling against callback signatures and ID tables. Runtime tests should cover device registration, driver binding, byte interrupt delivery, write paths, reconnect/rescan, nested child ports, and PS/2 command serialization where multiple serio ports share hardware.
