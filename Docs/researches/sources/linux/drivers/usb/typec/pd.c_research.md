# Research: sources/linux/drivers/usb/typec/pd.c

## Purpose
This file implements the USB Power Delivery sysfs class. It creates `usb_power_delivery` devices, child capability directories, and child PDO devices that expose decoded fixed, variable, battery, PPS, and SPR AVS supply attributes.

## Important APIs/Data Structures
- `struct pdo` wraps a `struct device`, PDO object position, and raw PDO value.
- `struct usb_power_delivery` and `struct usb_power_delivery_capabilities` are defined in `pd.h` and backed here by device types and release callbacks.
- `usb_power_delivery_register()`/`usb_power_delivery_unregister()` create and remove `/sys/class/usb_power_delivery/pdN` devices.
- `usb_power_delivery_register_capabilities()`/`usb_power_delivery_unregister_capabilities()` create role-specific `source-capabilities` or `sink-capabilities` directories and PDO child devices.
- `usb_power_delivery_link_device()` and `usb_power_delivery_unlink_device()` create/remove a `usb_power_delivery` sysfs symlink on another device.
- Attribute show helpers decode PDO bitfields using `linux/usb/pd.h` helpers such as `pdo_fixed_voltage()`, `pdo_max_current()`, and `pdo_apdo_type()`.

## Control Flow
The class is registered by `usb_power_delivery_init()` and removed by `usb_power_delivery_exit()`. A caller registers a PD instance with revision/version, then registers capabilities with an array of PDO values. `add_pdo()` selects the device type and attribute group based on source/sink role and PDO/APDO type, names each PDO child by object position and supply kind, and registers it under the capabilities device. Unregister paths walk children with `device_for_each_child()` before unregistering parent devices.

## Dependencies
The file depends on the device core, sysfs attribute groups, IDA allocation, `linux/usb/typec.h`, and `linux/usb/pd.h` PDO macros. Internal declarations come from `pd.h`.

## Integration Points
This is a class-level service used by USB Type-C/PD drivers that want to publish PD revision, version, and advertised capabilities to userspace. The symlink helpers let arbitrary devices point back to their registered PD object.

## Risks
Unsupported APDO types are skipped with a warning, so userspace may see incomplete capability data for newer APDO families. Attribute visibility for fixed PDO flags depends on object position and hides several fields except on PDO1. Callers must pass valid `desc->role` values because `cap_name` indexes directly by role. Device lifetime is tied to device-core reference counting; callers must unregister capability children before dropping their PD object.

## Test/Build Signals
Build signals are successful compilation with `linux/usb/pd.h` helpers available and exported symbols resolved. Runtime tests should register a PD object with fixed, variable, battery, PPS, and SPR AVS PDOs and verify sysfs names and units such as `mV`, `mA`, and `mW`; removal should leave no stale children or symlinks.
