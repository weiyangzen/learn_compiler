# Research: sources/linux/drivers/soundwire/bus_type.c

## Purpose
This file registers the Linux `soundwire` bus type and implements SoundWire slave-driver matching, probing, removal, shutdown, modalias generation, and driver registration helpers.

## Important APIs and Data Structures
- `sdw_bus_type` is the exported `struct bus_type` with match, probe, remove, and shutdown callbacks.
- `sdw_get_device_id()` matches a slave against a driver's `struct sdw_device_id` table.
- `sdw_slave_modalias()` and `sdw_slave_uevent()` expose module-autoload identifiers.
- `__sdw_register_driver()` and `sdw_unregister_driver()` are the exported driver registration APIs for SoundWire slave drivers.

## Control Flow
At postcore init, `sdw_bus_init()` initializes SoundWire debugfs and registers the bus. Driver matching only applies to SoundWire slave devices and compares manufacturer, part, optional SoundWire version, and optional class ID.

During probe, the code requires firmware description, verifies an ID-table match, attaches a PM domain without powering on, allocates a per-bus slave index, calls the slave driver's probe method, reads slave properties through driver ops, creates IRQ mapping if requested, initializes dynamic sysfs attributes, updates bus clock-stop timeout, marks the slave probed, and optionally reports the current hardware status to the driver.

Removal marks the slave unprobed under the device lock, calls the driver remove hook, and frees the slave index. Shutdown delegates to the driver's shutdown hook.

## Dependencies
This file depends on the Linux driver model, PM domains, SoundWire public types, SoundWire sysfs attribute groups, IRQ mapping helpers, and debugfs init/exit hooks declared in `bus.h`.

## Integration Points
- Slave codec/function drivers register through `__sdw_register_driver()`.
- The bus provides modalias strings in the form `sdw:mXXXXpXXXXvXXcXX`.
- Probe initializes sysfs and optional IRQ-domain mapping after the slave driver has populated properties.
- Current bus status is pushed to late-probed drivers through `update_status`.

## Risks
- Probe error paths after `dev_pm_domain_attach()` and after ID allocation do not visibly detach the PM domain in this file.
- Firmware description is mandatory, so hardware-discovered but firmware-undescribed slaves will not bind drivers even if IDs match.
- A driver without a probe method is rejected at registration time.
- The class and version fields are optional in matching; overly broad ID-table entries can match more devices than intended.

## Test and Build Signals
- Bus registration should happen at postcore init and support module exit cleanup.
- Driver-binding tests should validate exact and wildcard version/class matching.
- Uevent tests should confirm modalias formatting for representative slave IDs.
- Probe/remove tests should cover property read, IRQ mapping, sysfs init failure warning, and late status callback behavior.
