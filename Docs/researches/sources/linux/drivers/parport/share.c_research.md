# Research: sources/linux/drivers/parport/share.c

## Purpose
`share.c` is the parport resource manager. It registers the parport bus type, creates/destroys parport bus devices, registers pardevice clients on ports, notifies parport drivers about port arrival/removal, arbitrates exclusive port ownership, and implements reference/lifetime management for shared parallel-port access.

## Important APIs and Data Structures
- Exports driver APIs: `__parport_register_driver()` and `parport_unregister_driver()`.
- Exports port APIs: `parport_register_port()`, `parport_announce_port()`, `parport_remove_port()`, `parport_get_port()`, `parport_put_port()`, `parport_del_port()`, `parport_find_number()`, and `parport_find_base()`.
- Exports device APIs: `parport_register_dev_model()` and `parport_unregister_device()`.
- Exports arbitration APIs: `parport_claim()`, `parport_claim_or_block()`, and `parport_release()`.
- Global state includes `portlist`, `all_ports`, `parportlist_lock`, `full_list_lock`, and `registration_lock`.
- `dead_ops` is installed when a port is removed so stale callers cannot reach freed hardware callbacks.

## Control Flow
The bus is registered by `parport_bus_init()`. Low-level drivers allocate a `struct parport` with `parport_register_port()`, initialize hardware-specific fields, then call `parport_announce_port()`. Announcement registers proc/sysctl data, adds the port and IEEE 1284 slave ports to the active list, and calls registered drivers' `match_port()` hooks. Removal detaches drivers, tears down IEEE 1284 topology, replaces operations with `dead_ops`, removes active-list nodes, unregisters proc/sysctl state, and drops slave references. Client devices are registered beneath the port device, added to the physical port's device list, initialized through `ops->init_state()`, and optionally get per-device proc/sysctl state. Claiming preempts the current active device if its callback allows it, restores the new device's state, and maintains wait queues for blocking or wakeup-based clients. Release clears current ownership, saves state, and wakes or invites waiting devices.

## Dependencies
The file depends on Linux driver model bus/device APIs, module reference counting, locking primitives, wait queues, parport public structures, optional IEEE 1284 daisy-chain helpers, kmod module loading for `parport_lowlevel`, and proc/sysctl hooks from `procfs.c`.

## Integration Points
Low-level drivers such as `parport_pc.c` and `parport_sunbpp.c` register and announce ports here. Higher-level parport device drivers register `struct parport_driver` objects here and receive match/detach callbacks. Procfs registration is triggered from port/device lifecycle events. Interrupt entry points use `parport_irq_handler()` to call generic parport IRQ handling.

## Risks
Port and pardevice lifetime crosses driver-model references, module references, and internal lists; incorrect ordering can leak references or expose freed objects. Claim/release arbitration contains explicit comments about missing locking around wait-list scans, so race analysis is important. Preemption callbacks run under claim logic and must obey nonblocking constraints. Exclusive-device flags must be enforced both before and during list insertion. Loading `parport_lowlevel` is heuristic and depends on module aliases.

## Test and Build Signals
Testing should cover driver registration before and after port announcement, port find by number/base, registering multiple devices including exclusive and lurking devices, preemption acceptance/refusal, blocking claims interrupted by signals, port removal while clients exist, and module unload. Build signals include parport core as built-in/module and optional IEEE 1284 support.
