# Research: sources/linux/drivers/platform/raspberrypi/vchiq-interface/vchiq_bus.c

## Purpose
This file implements the lightweight VCHIQ bus used to represent firmware services as Linux devices and bind them to kernel VCHIQ drivers.

## Important APIs/Data Structures
- `vchiq_bus_type` defines the bus name, match, uevent, probe, and remove callbacks.
- `vchiq_device_register()` allocates and registers a `struct vchiq_device`.
- `vchiq_device_unregister()` unregisters a child device.
- `vchiq_driver_register()` and `vchiq_driver_unregister()` wrap generic driver registration for `struct vchiq_driver`.

## Control Flow
Device matching compares the device name with the driver name on `vchiq-bus`. Registration allocates a device, assigns parent, bus, DMA mask, release callback, and driver-management pointer from the parent, configures DMA from the parent OF node, then calls `device_register()`. Bus probe and remove translate generic `struct device` objects back to VCHIQ types and call driver callbacks.

## Dependencies
The file depends on Linux device model bus APIs, OF DMA configuration, DMA masks, and VCHIQ type definitions from the Raspberry Pi headers.

## Integration Points
`vchiq_arm.c` registers the bus and creates child devices such as `bcm2835-audio`. Client drivers register as `vchiq_driver` instances and receive probe/remove callbacks for matching names. Uevents expose a `MODALIAS=vchiq:<name>` string for module loading.

## Risks
Matching is string-based and not discoverable from firmware, so device names and driver names must remain coordinated manually. `vchiq_device_unregister()` assumes a non-null registered device. DMA configuration inherits from the parent node, so parent OF data must be valid for child clients.

## Test/Build Signals
Build requires `CONFIG_BCM2835_VCHIQ`. Runtime signals include a registered bus named `vchiq-bus`, uevents with `MODALIAS=vchiq:*`, and successful child driver probe callbacks.
