# Research: sources/linux/drivers/hwmon/via686a.c

## Purpose
This file implements a legacy hwmon driver for integrated sensors in VIA VT82C686A/B south bridges. It exposes five voltage inputs, two fans, three temperatures, limit registers, fan dividers, alarms, and a device name through manually created sysfs attributes.

## Important APIs/Data Structures
`struct via686a_data` stores the ISA I/O base, hwmon device, update lock, cache validity timestamp, cached voltage/fan/temp registers, fan divisors, and combined alarms. `via686a_read_value()` and `via686a_write_value()` perform port I/O relative to the detected base address. Conversion helpers cover voltage scaling (`IN_FROM_REG()`, `IN_TO_REG()`), fan tachometer scaling (`FAN_TO_REG()`, `FAN_FROM_REG()`), and temperature lookup-table conversions.

The sysfs surface is built from many `SENSOR_DEVICE_ATTR_*` entries collected in `via686a_attributes` and exposed through `via686a_group`.

## Control Flow
Discovery starts with the PCI driver matching the VIA 82C686 function. `via686a_pci_probe()` reads or forces the ISA sensor base address, verifies/enables the sensor block, registers the platform driver, creates a platform device for the I/O region, stores a PCI reference, and deliberately returns `-ENODEV` so other PCI drivers can still bind.

`via686a_probe()` reserves the I/O region, allocates state, initializes the chip, creates sysfs attributes, and registers hwmon. `via686a_update_device()` refreshes the cached register set every 1.5 seconds under `update_lock`; all read callbacks use this cache. Write callbacks parse userspace values, update the cached register, and write the chip under the same lock.

## Dependencies
The driver depends on PCI discovery, platform devices, ISA-style I/O ports, ACPI resource conflict checks, hwmon-sysfs, jiffies caching, and mutex locking. It uses `hwmon_device_register()` rather than the newer channel-info API.

## Integration Points
Integration points are the PCI ID table, module parameter `force_addr`, global platform device creation, manual sysfs group registration, and module init/exit around `pci_register_driver()`. The driver keeps a PCI device reference in `s_bridge` to pin the south bridge while the platform hwmon device exists.

## Risks
The driver supports only one device globally. `force_addr` can enable hardware at a requested base address and must be used carefully. Temperature conversion relies on historical lookup tables and board-specific calibration assumptions. The current source contains a duplicated `old = via686a_read_value(...FANDIV)` line in `fan_div_store()`, which is harmless but signals patch drift. Manual sysfs creation makes cleanup paths important.

## Test/Build Signals
Build signals are the PCI device table, platform driver, module init/exit, and module parameter. Tests should compile the PCI/platform handoff, verify cleanup after sysfs or hwmon registration failure, exercise cache refresh timing, and round-trip voltage, fan, fan divisor, and temperature limit writes.
