# Research: sources/linux/drivers/greybus/module.c

## Purpose

This file implements Greybus module devices. A module represents a removable component containing one or more Greybus interfaces, and this file creates, registers, enables, disables, deregisters, and releases those interface children.

## Important APIs/Data Structures

- `gb_module_create()` allocates a `struct gb_module` with a flexible array of interface pointers and creates each `gb_interface`.
- `gb_module_add()` registers the module and attempts to register/activate/enable all interfaces.
- `gb_module_del()` disables, deactivates, deletes, and deregisters all interfaces before deleting the module device.
- `gb_module_put()` drops all interface device references and the module reference.
- Sysfs attributes include `eject`, `module_id`, and `num_interfaces`.

## Control Flow

Creation sets module IDs, parent/driver-core metadata, sysfs groups, DMA mask, device name, and tracepoint, then creates sequential interfaces starting at the module's primary interface ID. If interface creation fails, already created interfaces and the module device are released.

`gb_module_add()` calls `device_add()` and then processes each interface. `gb_module_register_interface()` locks the interface, tries activation, registers the interface even for nonfatal activation failures, enables successfully activated interfaces, and deactivates on enable/add failures.

`gb_module_del()` iterates through interfaces, marks removed, optionally marks disconnected when the module was removed by SVC disconnect, disables and deactivates under the interface mutex, deletes interface devices, traces module deletion, and removes the module device.

The `eject` sysfs store path marks all interfaces ejected, disables/deactivates them, and asks the SVC to eject the primary interface.

## Dependencies

This file depends on interface lifecycle helpers, SVC ejection, Linux device attributes, dynamic allocation helpers, and Greybus tracepoints. It assumes the host device's SVC and module list are managed by `svc.c`.

## Integration Points

`svc.c` creates modules on deferred module-inserted events, adds them to `hd->modules`, and deletes/puts them on module-removed or host teardown. `interface.c` owns the detailed activation and bundle creation beneath each module. Userspace can trigger eject through the module sysfs attribute.

## Risks

The interface ID scheme assumes a module's interfaces occupy consecutive IDs beginning at the primary module ID. Eject and removal paths must set flags before activation races can start. Activation failure still may register an interface for visibility unless it is a dummy case, so consumers must inspect interface type/state. `gb_module_put()` must be called after `gb_module_del()` and list removal to release child references safely.

## Test/Build Signals

Build signals include references to interface and SVC helpers resolving. Runtime signals include module devices named `<bus>-<module>`, correct `module_id` and `num_interfaces` sysfs values, interface registration logs, successful SVC ejection on sysfs write, and clean module/interface tracepoints during hotplug removal.
