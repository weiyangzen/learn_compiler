# Research: sources/linux/drivers/usb/roles/class.c

## Purpose
`class.c` implements the USB role-switch class. It lets controller or mux drivers register a switch, lets consumers find and reference it through fwnode/device connections, exposes optional sysfs control, and emits uevents on role changes.

## Important APIs/Data Structures
The central object is `struct usb_role_switch`, which embeds `struct device`, a mutex, module ownership, cached `enum usb_role`, callback pointers `set`/`get`, optional endpoint/controller pointers, and a userspace-control flag. Exported APIs include `usb_role_switch_register()`, `usb_role_switch_unregister()`, `usb_role_switch_set_role()`, `usb_role_switch_get_role()`, `usb_role_switch_get()`, `fwnode_usb_role_switch_get()`, `usb_role_switch_put()`, `usb_role_switch_find_by_fwnode()`, and drvdata helpers.

## Control Flow
`subsys_initcall()` registers the `usb_role` class. Providers call `usb_role_switch_register()`, which validates the descriptor, allocates a switch, initializes locking and device fields, registers the device, and optionally adds connector component binding. Consumers locate a switch through parent `usb-b-connector` handling or generic device/fwnode connection matching. Role changes acquire the switch mutex, call the provider `set` callback, cache the role, and send a `KOBJ_CHANGE` uevent.

## Dependencies
The implementation depends on the driver core class/device model, fwnode properties, device-connection matching, component framework links, sysfs attributes, module reference counting, and `include/linux/usb/role.h` contracts.

## Integration Points
Registered switches appear under the `usb_role` class and may expose a `role` sysfs attribute when `allow_userspace_control` is true. Component binding creates bidirectional sysfs links between a connector and a role switch. Controller drivers use exported setters/getters; connector and Type-C code can find switches via fwnode links.

## Risks
Provider `set` callbacks are called under the class mutex, so callbacks must not re-enter the same switch path in a deadlocking way. `role_show()` indexes `usb_roles[role]` from `usb_role_switch_get_role()` and relies on providers returning valid enum values. Userspace control is intentionally hidden unless allowed, but providers must still enforce hardware-safe transitions.

## Test/Build Signals
Build requires `CONFIG_USB_ROLE_SWITCH`. Runtime signals include class device creation, correct `role` sysfs visibility, successful fwnode lookup, module reference balancing through get/put, and `USB_ROLE_SWITCH=<name>` uevents on changes.
