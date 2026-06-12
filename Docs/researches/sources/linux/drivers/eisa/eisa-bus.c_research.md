# Research: sources/linux/drivers/eisa/eisa-bus.c

## Purpose
This file implements Linux EISA bus registration, device discovery, sysfs attributes, driver matching, and root-bus probing. It scans EISA slots, decodes device signatures, requests I/O resources, and registers discovered `struct eisa_device` instances on `eisa_bus_type`.

## Important APIs and Data Structures
`struct eisa_device_info` maps EISA signatures to readable names when `CONFIG_EISA_NAMES` is enabled. The global `eisa_bus_type` provides `.match` and `.uevent`. `eisa_driver_register()` and `eisa_driver_unregister()` are exported for EISA drivers. Module parameters `enable_dev[]` and `disable_dev[]` force per-bus/slot enablement state.

## Control Flow
`postcore_initcall(eisa_init)` registers the bus. Root providers call `eisa_root_register()`, which reserves the root I/O span, assigns a bus number, and calls `eisa_probe()`. Probing first validates slot 0 as the mainboard unless force probing is allowed, then scans slots 1 through `root->slots`. Each slot requests resources, decodes the EISA signature from I/O space, initializes device identity/state, applies forced enable/disable parameters, and registers the device plus `signature`, `enabled`, and `modalias` sysfs attributes.

## Dependencies
The file depends on `include/linux/eisa.h`, device core, module parameters, I/O port resource management, and architecture I/O helpers `inb()`/`outb()`. With `CONFIG_EISA_NAMES`, it includes generated `devlist.h`.

## Integration Points
Root providers in `pci_eisa.c` and `virtual_root.c` call `eisa_root_register()`. EISA function drivers bind through `eisa_bus_type` using signature tables and receive modalias uevents formatted by `EISA_DEVICE_MODALIAS_FMT`. The exported `EISA_bus` symbol supports legacy drivers.

## Risks
Device probing performs raw legacy I/O reads and optional VLB priming writes, so incorrect root resources can disturb hardware. Resource request failure for slot 0 blocks probing unless forced. `decode_eisa_sig()` returns a static buffer used immediately, so it is safe in the init-only serial scan but unsuitable for concurrent reuse.

## Test and Build Signals
Successful runtime signals include `EISA bus registered`, root probing logs, mainboard detection, slot detection counts, and sysfs entries under the EISA bus. Build coverage depends on `CONFIG_EISA`; readable names depend on generated `devlist.h` under `CONFIG_EISA_NAMES`.
