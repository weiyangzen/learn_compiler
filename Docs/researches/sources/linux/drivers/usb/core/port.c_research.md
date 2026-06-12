# Research: sources/linux/drivers/usb/core/port.c

## Purpose
`port.c` implements `usb_port` devices, their sysfs attributes, runtime power management, USB2/USB3 peer-port linking, Type-C connector component binding, and creation/removal of per-port device objects for hubs.

## Important APIs/Data Structures
- `usb_hub_create_port_device()` allocates and registers a `struct usb_port` for a hub port.
- `usb_hub_remove_port_device()` tears down peer links, connector components, sysfs references, and the port device.
- `usb_port_device_type` supplies release and runtime-PM operations.
- Sysfs attributes expose `connect_type`, `state`, `location`, `quirks`, `over_current_count`, `disable`, `early_stop`, and for USB3 ports `usb3_lpm_permit`.
- `link_peers()`, `find_and_link_peer()`, and `unlink_peers()` maintain high-speed/superspeed peer relationships.
- `connector_ops` binds USB ports to connector devices and notifies Type-C when a child is already attached.

## Control Flow
Port creation allocates the port and PM-QOS request, determines OF connect type, initializes fields, chooses attribute groups, registers the device, caches the `state` sysfs node, installs a no-poweroff PM-QOS default, adds the connector component, links a peer if possible, enables runtime PM, and optionally exposes PM-QOS poweroff policy when the hub or ACPI can manage port power.

Sysfs `disable` operations take hub and interface PM references, break active sysfs protection to avoid unregister deadlocks, lock the hub device, optionally disconnect a child, toggle port power, wait for power-good delay, and clear status-change features. Runtime suspend similarly powers off the port when policy permits; runtime resume powers it back on, handles peer ordering, waits for reconnect, and requests child resume if needed.

Peer linking first tries firmware location matches across the shared HCD domain. Without location data it links root-hub ports by shared HCD or downstream hubs through their upstream peer. Links are represented both in memory and via reciprocal sysfs links.

## Dependencies
- Hub internals from `"hub.h"`, including `struct usb_hub`, port power helpers, debounce, and feature clear operations.
- OF connect-type helper from `linux/usb/of.h`.
- ACPI port power management helpers when enabled.
- Runtime PM, PM-QOS, sysfs/kernfs, component framework, and Type-C attach APIs.

## Integration Points
- Hub enumeration/configuration calls create/remove port devices.
- `usb-acpi.c` can update `connect_type` and `location` through ACPI companion discovery.
- Power-management policy is exposed to userspace through sysfs and PM-QOS.
- USB3 LPM policy updates call `usb_disable_lpm()`/`usb_enable_lpm()` on connected children.

## Risks
- Port power toggling races with hub removal, child disconnect, and sysfs active protection; the code uses explicit locks and kernfs active-protection breaks.
- Incorrect peer linking can make port power management unreliable; failure sets `usb_port_block_power_off` globally after warning.
- Runtime suspend can power off a port only when PM-QOS permits and the hub is not resetting.
- `disable_store()` can disconnect a child and clear hardware features, so user writes are destructive.

## Test/Build Signals
- Exercise with USB2/USB3 roothub peers, external hubs, location-described ports, Type-C connector components, and ACPI/OF port descriptions.
- Runtime-PM tests should cover port poweroff/resume, child reconnect, peer references, and PM-QOS user policy exposure.
