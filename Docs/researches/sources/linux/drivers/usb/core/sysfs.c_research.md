# Research: sources/linux/drivers/usb/core/sysfs.c

## Purpose
`sysfs.c` defines sysfs attributes and binary attributes for USB devices, USB buses/root hubs, and USB interfaces. It exposes descriptors, configuration state, authorization, power-management controls, LPM settings, interface metadata, wireless status, and helper functions for adding/removing dynamic sysfs files.

## Important APIs/Data Structures
- Device attribute groups: `dev_attr_grp`, `dev_string_attr_grp`, and `dev_bin_attr_grp`, exported via `usb_device_groups[]`.
- Interface attribute groups: `intf_attr_grp`, `intf_assoc_attr_grp`, and `intf_wireless_status_attr_grp`, exported via `usb_interface_groups[]`.
- Dynamic helpers: `usb_create_sysfs_dev_files()`, `usb_remove_sysfs_dev_files()`, `usb_create_sysfs_intf_files()`, `usb_remove_sysfs_intf_files()`, and `usb_update_wireless_status_attr()`.
- Writable control attributes include `bConfigurationValue`, `avoid_reset_quirk`, `authorized`, `remove`, power `autosuspend`/`level`, USB2 LPM controls, root-hub `authorized_default`, root-hub `interface_authorized_default`, and interface `authorized`.
- Binary attributes `descriptors` and `bos_descriptors` expose raw descriptor bytes.

## Control Flow
Static groups expose descriptor and identity fields when the device or interface is registered. Some visibility callbacks hide missing strings, missing BOS descriptors, absent IADs, or unavailable wireless status. Dynamic device-file creation merges PM and persist groups and adds root-hub default-authorization attributes. Dynamic interface-file creation optionally caches the interface string descriptor and creates an extra `interface` file.

Writable paths translate sysfs input into core operations: `bConfigurationValue_store()` locks the device and calls `usb_set_configuration()`, `authorized_store()` calls authorization helpers, `remove_store()` unconfigures then removes the device, PM attributes tune runtime-PM policy and LPM settings, and interface authorization can force unbind through `usb_deauthorize_interface()`.

## Dependencies
- Device model sysfs helpers, binary attributes, kobject uevents, and kernfs active-protection handling.
- USB core helpers from `"usb.h"` and HCD access through `linux/usb/hcd.h`.
- Runtime PM when `CONFIG_PM` is enabled.
- OF `devspec` attribute when `CONFIG_OF` is enabled.

## Integration Points
- Device and interface registration code attaches `usb_device_groups` and `usb_interface_groups`.
- `message.c` calls the dynamic interface file helpers when altsettings change and dynamic device file helpers around configuration/lifecycle events.
- Userspace tools read these attributes for USB topology and descriptor information and write authorization, removal, configuration, and PM policy controls.

## Risks
- Writable sysfs attributes can trigger destructive operations such as unconfiguration, removal, interface unbind, or port/device PM changes.
- Many show/store paths take USB device locks; sysfs active-protection breaks are needed in deauthorization paths to avoid unregister deadlocks.
- Raw descriptor reads depend on descriptor lengths captured during enumeration.
- PM/LPM attributes are conditional and hardware-specific; enabling unsupported settings can fail through lower-level helpers.

## Test/Build Signals
- Validate with `CONFIG_PM` and `CONFIG_OF` both enabled and disabled.
- Runtime tests should read descriptor binaries, toggle configuration and authorization, remove devices through sysfs, inspect interface modalias/IAD/wireless attributes, and exercise USB2/USB3 LPM attributes.
