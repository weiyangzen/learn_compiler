# Research: sources/linux/include/linux/gameport.h

## Purpose
This header defines the legacy gameport bus interface for joystick-style gameport hardware and drivers. It provides port registration, driver registration, polling support, driver-private data access, and inline wrappers around per-port operations.

## Important APIs/Data Structures
`struct gameport` describes a port with private data, names, I/O identity, speed/fuzz settings, hardware callbacks, poll timer state, parent/child links, bound driver, device object, and list node. `struct gameport_driver` provides connect, reconnect, disconnect callbacks and a `device_driver`. APIs include `gameport_open()`, `gameport_close()`, registration helpers, `gameport_allocate_port()`, `gameport_free_port()`, driver data helpers, driver pinning, `module_gameport_driver()`, polling controls, and inline read/calibration wrappers.

## Control Flow
Port providers allocate and register `struct gameport`; driver core matching invokes `connect()`. A bound driver opens the port, uses trigger/read/cooked/calibrate operations, optionally installs a poll handler, and later closes. Registration functions become no-ops for ports when gameport support is unreachable.

## Dependencies
The header depends on lists, mutexes, the device model, timers, slab allocation, module registration macros, and UAPI gameport modes.

## Integration Points
It plugs into the Linux device model as a bus-like legacy input subsystem. Input drivers use it to bind to gameport devices and expose joystick events elsewhere.

## Risks
This is legacy API; new code should generally avoid it. Callback pointers must be initialized before use. Polling uses timer state and locking, so disconnect/open/close races require care.

## Test/Build Signals
Build with `CONFIG_GAMEPORT` reachable and disabled. Runtime signals include port registration, driver bind/unbind, open/close paths, polling start/stop, and cooked/raw read behavior on supported hardware or emulation.
