# Research: sources/linux/arch/sparc/kernel/vio.c

## Purpose
This file provides the SPARC virtual I/O bus implementation: device matching, probe/remove dispatch, MDESC/OBP-backed device discovery, hotplug handling, and root/channel device creation.

## Important APIs/Data Structures
- Bus registration and driver APIs: `__vio_register_driver()`, `vio_unregister_driver()`.
- Discovery helpers: `vio_vdev_node()`, `vio_fill_channel_info()`, `vio_create_one()`, `vio_add()`, and `vio_remove()`.
- Bus objects: `vio_bus_type`, `root_vdev`, `cdev_cfg_handle`, and MDESC notifier clients.
- Sysfs attributes: `devspec`, `type`, `modalias`, and `obppath`.

## Control Flow
- `vio_init()` registers the VIO bus, locates the `channel-devices` MDESC/OBP nodes, validates compatibility and config handle, creates the root VIO device, then registers MDESC notifiers.
- When MDESC reports virtual-device-port or domain-services-port nodes, notifier callbacks create `struct vio_dev` instances under the root bus device.
- Driver probe uses `vio_match_device()` against each driver's `vio_device_id` table and lazily allocates virqs from the hypervisor if the driver wants interrupts.
- Removal finds the matching child by current MDESC node identity and unregisters it.

## Dependencies
- Depends on firmware descriptions from `asm/mdesc.h`, device-tree nodes, sun4v interrupt-building helpers, and the generic Linux driver core.
- Uses `struct vio_dev` and `struct vio_driver` contracts from `asm/vio.h`.

## Integration Points
- VIO client drivers register on `vio_bus_type`.
- `viohs.c` and individual VIO front-end drivers consume the discovered `struct vio_dev` objects and channel metadata.
- MDESC notifier wiring means runtime firmware updates can add/remove devices dynamically.

## Risks
- Device identity is partly synthesized from MDESC properties and config handles; mistakes here can break hotplug matching or produce unstable names.
- The root setup mixes MDESC and OBP views of firmware, so inconsistency between those sources can leave half-initialized devices.
- IRQ teardown is explicitly incomplete; remove paths rely on higher layers tolerating that limitation.

## Test/Build Signals
- Registered as a `postcore_initcall`, so failures happen early in boot.
- Sysfs attributes and exported registration helpers are strong signs this is the stable bus-facing interface for SPARC VIO drivers.

