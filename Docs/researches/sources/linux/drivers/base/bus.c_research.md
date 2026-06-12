# Research: sources/linux/drivers/base/bus.c

## Purpose
`bus.c` is the Linux driver core's bus-management layer. It owns bus registration, per-bus sysfs layout, driver and device membership on a bus, device/driver iteration helpers, notifier hooks, subsystem interface registration, and support for synthetic top-level subsystem buses like `/sys/devices/system` and `/sys/devices/virtual`.

## Important APIs and Data Structures
- `struct subsys_private`: the internal backing object for a `struct bus_type`; it carries the bus kset, device and driver klists, interface list, notifier head, mutex, `drivers_autoprobe` flag, and optional root device.
- `bus_to_subsys()`, `bus_get()`, `bus_put()`: translate an external `struct bus_type` into the internal `subsys_private` with explicit reference management.
- Device-facing helpers: `bus_add_device()`, `bus_probe_device()`, `bus_remove_device()`, `bus_rescan_devices()`, `device_reprobe()`.
- Driver-facing helpers: `bus_add_driver()`, `bus_remove_driver()`, `driver_find()`.
- Iteration and lookup helpers: `bus_for_each_dev()`, `bus_find_device()`, `bus_find_device_reverse()`, `bus_for_each_drv()`.
- Bus lifecycle and metadata helpers: `bus_register()`, `bus_unregister()`, `bus_create_file()`, `bus_remove_file()`, `bus_register_notifier()`, `bus_unregister_notifier()`, `bus_notify()`, `bus_sort_breadthfirst()`, `bus_get_dev_root()`.
- Subsystem-specialization helpers: `subsys_interface_register()`, `subsys_interface_unregister()`, `subsys_system_register()`, `subsys_virtual_register()`.
- Sysfs attribute plumbing uses `bus_attribute`, `driver_attribute`, `driver_override`, `drivers_autoprobe`, `drivers_probe`, `bind`, `unbind`, and synthetic `uevent` attributes.

## Control Flow
- Bus bring-up starts in `bus_register()`: allocate `subsys_private`, name and register the bus kset, create `uevent`, `devices`, and `drivers` sysfs nodes, initialize mutexes/klists/notifier state, add probe-control files, then publish bus-specific attribute groups.
- Device registration path enters `bus_add_device()`: attach bus-level device groups, optionally add `driver_override`, create `subsystem` and reverse device links in sysfs, then append the device to `sp->klist_devices`. `bus_probe_device()` later runs `device_initial_probe()` and notifies registered subsystem interfaces.
- Device teardown is the mirror image in `bus_remove_device()`: notify interfaces, remove sysfs links and groups, drop the device from the bus klist, detach the bound driver, then release both the temporary `bus_to_subsys()` reference and the long-lived membership reference established in `bus_add_device()`.
- Driver registration path enters `bus_add_driver()`: allocate `driver_private`, register the driver's kobject under the bus driver kset, add it to the driver klist, optionally autoprobe existing devices via `driver_attach()`, create module/sysfs links, and expose `uevent`, `bind`, and `unbind` controls.
- Driver teardown in `bus_remove_driver()` removes sysfs groups and control files, drops the klist membership, detaches from devices, removes module links, releases the driver kobject, and drops both retained bus references.
- Manual rebinding support is split between `unbind_store()`, `bind_store()`, `drivers_probe_store()`, and `drivers_autoprobe_store()`. These sysfs entry points let userspace detach a specific device, trigger a targeted reprobe, or enable/disable bus-wide autoprobing.
- Iteration helpers all follow the same pattern: translate bus to `subsys_private`, initialize a `klist_iter` over devices or drivers, invoke the callback or match predicate, then exit the iterator and drop the subsystem reference.
- `subsys_interface_register()` and `subsys_interface_unregister()` maintain side-band listeners attached to a bus. Registration adds the interface to `sp->interfaces` and replays `add_dev` over current members; unregister performs the inverse replay with `remove_dev`.
- `subsys_system_register()` and `subsys_virtual_register()` build specialized subsystem buses with root devices placed under `/sys/devices/system` or `/sys/devices/virtual`, using the shared `subsys_register()` helper.

## Dependencies
- Core driver-model internals from `"base.h"` supply `subsys_private`, device-private conversions, and common helpers.
- Sysfs and kobject infrastructure are central: `kset_register()`, `sysfs_create_file()`, `sysfs_create_groups()`, `sysfs_create_link()`, `kobject_synth_uevent()`.
- Driver binding and probing integrate with routines declared elsewhere in driver core, including `driver_attach()`, `device_attach()`, `device_driver_attach()`, `device_driver_detach()`, `device_release_driver()`, and `device_initial_probe()`.
- Module ownership flows through `module_add_driver()` and `module_remove_driver()`.
- PM-related ordering constraints show up indirectly through includes like `"power/power.h"` and through parent-lock handling in `bus_rescan_devices_helper()`.

## Integration Points
- `core.c` calls `bus_add_device()`, `bus_probe_device()`, and `bus_remove_device()` from the generic device lifecycle, so bus semantics are inserted into the broader `device_add()` and `device_del()` flow.
- Bus drivers export `struct bus_type` instances that depend on this file to materialize `/sys/bus/<name>`, `/sys/bus/<name>/devices`, and `/sys/bus/<name>/drivers`.
- Userspace interacts through sysfs controls for rebinding, reprobe, autoprobe, and synthetic uevents.
- Other driver-core code consumes bus iterators and notifiers to inspect members or react to add/remove/bind transitions.
- Container- and subsystem-style buses, such as `container_subsys` in `container.c`, rely on `subsys_system_register()` for system-bus registration.

## Risks
- Reference counting is subtle: many paths intentionally hold an extra `subsys_private` reference for the lifetime of a registered device or driver, and teardown must drop two references. Missing one side would leak or prematurely free the bus internals.
- Sysfs setup is multi-stage with partial rollback. Failures after some links or groups are created rely on ordered unwinding; regressions here usually show up as stale links or unbalanced references.
- Rebind and reprobe interfaces can change live driver attachment from userspace, so correctness depends on lower-level probe/remove paths tolerating dynamic detach/attach.
- `drivers_autoprobe` alters bus-wide matching behavior, which can mask ordering bugs if consumers expect deferred binding.
- `bus_sort_breadthfirst()` mutates device ordering under the bus klist and depends on a caller-supplied comparator behaving consistently.

## Test and Build Signals
- Build-time signals: the file exports many GPL symbols, so breakage commonly appears as link failures in bus consumers; it also initializes global bus roots in `buses_init()` via `__init`.
- Runtime signals are mostly sysfs-visible: successful registration creates `/sys/bus/<name>` trees, `drivers_autoprobe` and `drivers_probe` files, and per-device `subsystem` links.
- There are no selftests in this file. Practical validation comes from successful device enumeration, expected driver autoprobing, sysfs bind/unbind behavior, and notifier/interface callbacks firing during device add/remove.
