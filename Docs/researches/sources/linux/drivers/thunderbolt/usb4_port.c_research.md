# Research: sources/linux/drivers/thunderbolt/usb4_port.c

## Purpose
This file implements the Linux device model representation of a USB4 port. It creates `usb4_port` devices under Thunderbolt switches, exposes sysfs attributes for link state and offline retimer service mode, links USB4 ports to USB Type-C connector devices through the component framework, and manages runtime PM behavior for those port devices.

## Important APIs and Data Structures
- `usb4_port_device_add()` allocates, initializes, registers, and runtime-PM-enables a `struct usb4_port`.
- `usb4_port_device_remove()` removes the component binding and unregisters the device.
- `usb4_port_device_resume()` restores offline mode after resume when needed.
- `usb4_usb3_port_match()` is exported and matches a USB4 port device to a USB3 firmware node by NHI fwnode and `usb4-port-number`.
- Sysfs attributes are `link`, `offline`, and `rescan`; `offline` and `rescan` are conditionally visible through `service_attr_is_visible()`.
- `connector_ops` binds and unbinds reciprocal sysfs links between a USB4 port device and a connector device.

## Control Flow
Device creation starts with `usb4_port_device_add()`: allocate `struct usb4_port`, set `dev.type`, parent, and name, call `device_register()`, add component operations, mark downstream ports wake-capable, and enable no-callback autosuspended runtime PM. Removal reverses component registration and unregisters the device.

The `link` sysfs read takes `tb->lock`, then reports `usb4`, `tbt`, or `none` based on upstream switch state, remote switch state, or XDomain link state. Writing `offline=1` runtime-resumes the device, locks the Thunderbolt domain, rejects connected ports, powers on retimers through ACPI, sends the USB4 router offline sideband operation, scans retimers without forcing a full rescan, and records `usb4->offline`. Writing `offline=0` brings the router online, powers off retimers, removes retimer objects, and clears the offline flag. Writing `rescan=1` requires an already-offline port, removes existing retimer devices, and scans again with full rescan behavior.

## Dependencies
The file depends on `tb.h` for `struct usb4_port`, `struct tb_port`, `struct tb_switch`, locking, port indexing, retimer helpers, and USB4 router online/offline helpers. It uses Linux component framework APIs, firmware-node property APIs, sysfs attributes, runtime PM, and device-model registration functions.

## Integration Points
The file is called from `usb4_switch_add_ports()` and `usb4_switch_remove_ports()` in `usb4.c`. It integrates USB4 port devices with Type-C connector devices by creating sysfs links during component binding. Its USB3 matching helper is designed for component matching by USB3 port drivers or Type-C/USB topology code. Offline and rescan sysfs controls integrate with retimer management and ACPI retimer power sequencing.

## Risks
Offline mode is valid only when no remote router is connected; missing that check could disrupt an active topology. The offline path relies on platform support for retimer power cycling and sideband access; failures must unwind by powering retimers back off and/or bringing routers online. `pm_runtime_get_sync()` return values are not used directly, so failures rely on later hardware operations surfacing the error. Component sysfs link creation is bidirectional and must unwind the first link if the second fails.

## Test/Build Signals
Build signals are successful compilation with Thunderbolt USB4, component, property, and PM APIs available. Runtime signals include `usb4_portN` devices appearing under USB4 switches, the `link` attribute matching connected USB4/TBT/XDomain state, conditional visibility of `offline`/`rescan` only when `can_offline` is set, connector symlinks appearing when component binding succeeds, and retimer enumeration working after offline/rescan cycles.
