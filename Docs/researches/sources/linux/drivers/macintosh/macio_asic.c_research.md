# Research: sources/linux/drivers/macintosh/macio_asic.c

## Purpose
`macio_asic.c` implements the MacIO bus and PCI glue for devices inside Apple MacIO ASICs. It converts Open Firmware child nodes into `struct macio_dev` devices, registers the `macio` bus type, and provides driver/resource management helpers.

## Important APIs/Data Structures
- `macio_bus_type` supplies match, uevent, probe/remove/shutdown/suspend/resume, and device attribute groups.
- `macio_register_driver()` and `macio_unregister_driver()` wrap driver-core registration.
- `macio_dev_get()`/`macio_dev_put()` manage device references.
- `macio_request_resource(s)` and `macio_release_resource(s)` reserve MMIO resources; `macio_enable_devres()` enables managed release.
- `macio_add_one_device()` creates and registers each `struct macio_dev`.

## Control Flow
`postcore_initcall` registers the bus. PCI probe matches Apple PCI devices, finds the corresponding `macio_chip`, records the PCI device, handles ordering quirks for secondary chips, and scans OF children. Device creation sets DMA properties, names the device from chip/index/reg, parses interrupts/resources with quirks, adds missing Gatwick resources, and registers the OF platform device on the MacIO bus. Driver probe increments the device reference, matches against OF IDs, calls the `macio_driver` probe, and drops the reference on failure.

## Dependencies
This file depends on PCI, Open Firmware, OF platform devices, Linux driver core, resource management, and PowerMac feature-discovered `macio_chip` data. It also imports sysfs attribute groups from `macio_sysfs.c`.

## Integration Points
Most other files in this group integrate through this bus: `mediabay.c` and `rack-meter.c` register `macio_driver` instances; child MacIO devices expose sysfs metadata via `macio_dev_groups`; resource helpers are the expected way for MacIO drivers to claim MMIO ranges.

## Risks
MacIO hot-remove is unsupported and `macio_pci_remove()` panics. Resource handling intentionally tolerates old device-tree bugs, so inserted resource conflicts are warnings, not hard failures. Some fixup code is hardware-specific, and one Gatwick IDE fixup writes two IRQs at index 0, which may overwrite the first mapping.

## Test/Build Signals
Build signal is successful MacIO bus compilation with PCI/OF support. Runtime signals are `MacIO PCI driver attached...`, populated `/sys/bus/macio/devices`, correct modalias generation, and successful probing of MacIO child drivers using parsed resources and interrupts.
