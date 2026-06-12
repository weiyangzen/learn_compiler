# Research: sources/linux/drivers/usb/core/of.c

## Purpose
`of.c` contains USB device-tree helpers. It maps hub ports and interfaces to OF nodes, detects combined device/interface nodes, and derives USB port connect types from child nodes or OF graph links.

## Important APIs/Data Structures
- `usb_of_get_device_node(struct usb_device *hub, int port1)` finds a child node whose `reg` property equals a one-based hub port number.
- `usb_of_has_combined_node(struct usb_device *udev)` detects a shared node for a device with one configuration and one interface.
- `usb_of_get_connect_type(struct usb_device *hub, int port1)` returns `USB_PORT_CONNECT_TYPE_UNKNOWN`, `USB_PORT_CONNECT_TYPE_HOT_PLUG`, `USB_PORT_CONNECT_TYPE_HARD_WIRED`, or `USB_PORT_NOT_USED`.
- `usb_of_get_interface_node(struct usb_device *udev, u8 config, u8 ifnum)` finds an interface node whose two-cell `reg` property matches interface number and configuration value.

## Control Flow
Device lookup iterates children of `hub->dev.of_node` and compares `reg` to `port1`. Connect-type lookup first checks whether the hub node has OF graph endpoints or child devices; if not, the type remains unknown. If graph data exists, an available remote endpoint marks the port hotplug. A matching available child node takes precedence as hard-wired. If the hub has graph/child descriptions but the port is absent, it is treated as not used.

## Dependencies
- Device-tree APIs from `linux/of.h` and `linux/of_graph.h`.
- USB OF declarations from `linux/usb/of.h`.
- USB descriptor fields on `struct usb_device`.

## Integration Points
- `message.c` uses `usb_of_has_combined_node()` and `usb_of_get_interface_node()` while creating USB interface devices.
- `port.c` uses `usb_of_get_connect_type()` when creating `struct usb_port` devices.
- Platform DT bindings for USB hubs, connectors, and hard-wired devices determine behavior.

## Risks
- Incorrect `reg` values or graph endpoints can cause ports to be classified as unused, hotplug, or hard-wired incorrectly.
- Refcounts matter: functions returning nodes return references that callers must put.
- Combined-node detection is intentionally narrow and only applies to a single-interface device shape.

## Test/Build Signals
- Requires `CONFIG_OF` users in the USB core, although this source itself is built with OF APIs available.
- Validate with DT-described hubs that include graph connectors, hard-wired child devices, disabled nodes, and interface child nodes.
