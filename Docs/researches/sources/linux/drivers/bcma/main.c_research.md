# Research: sources/linux/drivers/bcma/main.c

## Purpose
This file is the BCMA bus subsystem core. It defines the Linux `bus_type` for BCMA devices, handles bus/core registration and unregistration, coordinates core-specific early/full initialization, wires in OF metadata and IRQs, and provides the driver-model glue used by BCMA child drivers.

## Important APIs/Data Structures
- `static const struct bus_type bcma_bus_type`: BCMA bus registration, matching, probing, removal, and uevent generation.
- `void bcma_init_bus(struct bcma_bus *bus)`: allocates a bus number, initializes the core list, and detects chip info.
- `int bcma_bus_register(struct bcma_bus *bus)`: full scan and initialization path.
- `int __init bcma_bus_early_register(struct bcma_bus *bus)`: reduced early-boot scan/init path for SoCs.
- `void bcma_unregister_cores(struct bcma_bus *bus)` and `void bcma_bus_unregister(struct bcma_bus *bus)`: teardown.
- `unsigned int bcma_core_irq(struct bcma_device *core, int num)`: host-type-aware IRQ resolution.
- `int __bcma_driver_register(struct bcma_driver *drv, struct module *owner)` / `bcma_driver_unregister()`: child driver registration helpers.
- Core objects are `struct bcma_bus`, `struct bcma_device`, and per-core driver state such as `drv_cc`, `drv_pci[]`, `drv_pcie2`, `drv_mips`, and `drv_gmac_cmn`.

## Control Flow
- `bcma_init_bus()` assigns a unique bus number under `bcma_buses_mutex`, initializes the list head, and calls `bcma_detect_chip()`.
- `bcma_bus_register()` is the main path:
  1. Scan cores with `bcma_bus_scan()`.
  2. Early-init ChipCommon and the first PCIe core so SPROM access works.
  3. Populate OF child devices if a parent device node exists.
  4. Register any “early needed” flash-related cores first.
  5. Load SPROM via `bcma_sprom_get()`.
  6. Fully initialize ChipCommon, ChipCommon B, MIPS, PCIe, PCIe Gen2, and GMAC-common cores if present.
  7. Register remaining child cores and platform helpers like GPIO/watchdog.
- `bcma_register_devices()` deliberately skips cores handled internally by BCMA itself, OF-disabled cores, and extra BCM4706 GMAC instances.
- Suspend/resume paths walk all registered cores, call child BCMA driver suspend/resume hooks, and reinitialize ChipCommon on resume.
- Bus matching and probe/removal are standard Linux driver-model shims: compare against `bcma_device_id` tables, then call driver-specific `probe/remove` callbacks while balancing device references.

## Dependencies
- Generic kernel bus/device infrastructure.
- OF address/IRQ/platform helpers for SoC integration.
- BCMA scanning, SPROM parsing, ChipCommon, MIPS, PCIe, GPIO, flash, and watchdog helpers from the rest of the subsystem.

## Integration Points
- `host_soc.c` and `host_pci.c` hand populated `struct bcma_bus` objects into `bcma_bus_register()`.
- All BCMA child drivers register through `bcma_driver_register()` wrappers and match against `bcma_bus_type`.
- Device-tree integration happens here via `bcma_of_fill_device()`, `bcma_of_get_irq()`, and `of_platform_default_populate()`.

## Risks
- Initialization order is tight: PCIe early init must precede SPROM reads, flash-capable cores must be registered before SPROM fallback paths that may depend on them, and ChipCommon is partially initialized twice by design.
- `bcma_unregister_cores()` mixes unregistering externally visible devices with freeing internally handled cores; mistakes there would leak or double-release device references.
- `bcma_core_irq()` has host-specific policies, including MIPS IRQ remapping and OF fallback, so incorrect host-type setup earlier in the stack would propagate into broken interrupts.

## Test/Build Signals
- Module metadata and `module_init/module_exit` are defined here.
- Bus registration may happen early with `fs_initcall` for built-in kernels.
- Healthy operation is visible through per-core sysfs attributes, successful driver matches/probes, valid `MODALIAS=bcma:...` uevents, and logs such as `"Bus registered"` / `"Early bus registered"`.
