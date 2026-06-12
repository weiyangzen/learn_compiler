# Research: sources/linux/drivers/firewire/core-device.c

## Purpose
This file implements FireWire device discovery, configuration ROM reading/parsing, sysfs attributes, unit-device creation and driver matching, device lifecycle across bus resets, cdev registration state, broadcast-channel setup, and optional KUnit tests for device attributes.

## Important APIs/Data Structures
Exports include `fw_csr_iterator_init()`, `fw_csr_iterator_next()`, `fw_csr_string()`, `fw_bus_type`, `fw_device_enable_phys_dma()`, `fw_workqueue`, and `fw_node_event()`. Important internals are `config_rom_attribute`, `config_rom_attributes`, `fw_unit_type`, `fw_device_type`, `fw_device_rwsem`, `fw_device_xa`, `fw_cdev_major`, and delayed work callbacks for init, refresh, update, and shutdown. Device quirks are detected from bus info block and root directory signatures.

## Control Flow
Topology events call `fw_node_event()`. Created nodes allocate a minimal `fw_device`, link it to the node, and schedule delayed config ROM scanning. Initialization reads the ROM with retry/backoff, parses recursive directories, detects quirks and speed, optionally reuses a gone device with matching ROM identity, registers `/dev/fwN` backed devices, creates unit children, emits notices, and schedules bus-manager work for root nodes. Reset/update events refresh node IDs and generation before scheduling refresh or update work. Destroy/link-off events mark devices gone and schedule shutdown, which removes cdev clients, unregisters units/devices, erases the xarray minor, and drops references.

## Dependencies
The file depends on the Linux device/bus/sysfs model, xarray minor allocation, rwsem serialization for config ROM and unit directory access, workqueues, random seeding, FireWire transaction reads, cdev callbacks from `core-cdev.c`, bus-manager scheduling from `core-card.c`, and constants from FireWire headers. It conditionally includes `device-attribute-test.c` when `CONFIG_FIREWIRE_KUNIT_DEVICE_ATTRIBUTE_TEST` is set.

## Integration Points
FireWire protocol drivers bind to `fw_unit` devices on `fw_bus_type` using `ieee1394_device_id` modalias matching. Userspace accesses node devices through `fw_device_ops` and sysfs attributes such as `config_rom`, `guid`, `units`, `modalias`, `rom_index`, and ROM-derived vendor/model fields. Bus-manager code queries root-device state and quirks. Cdev clients receive update/remove events from this layer.

## Risks
The source text in this subset contains apparent duplicated lines such as duplicate `return driver->probe(...)`, duplicate `struct entry_match {`, and duplicate `if (atomic_cmpxchg...` fragments; those are likely compile blockers if not artifacts of the source snapshot. Runtime risks include stale node ID/generation pairs if memory barriers are violated, config ROM firmware bugs, delayed work racing with device removal, and sysfs attribute generation depending on ROM layout variants.

## Test/Build Signals
Build signals are crucial because the visible duplicated fragments should be caught by `CONFIG_FIREWIRE` compilation. KUnit signal comes from `CONFIG_FIREWIRE_KUNIT_DEVICE_ATTRIBUTE_TEST`, which exercises simple and legacy AV/C config ROM attribute extraction and modalias ID merging. Runtime signals include correct `/dev/fwN` creation, unit modalias uevents, sysfs ROM attributes, retry behavior on busy ROM reads, and clean hot-unplug shutdown.
