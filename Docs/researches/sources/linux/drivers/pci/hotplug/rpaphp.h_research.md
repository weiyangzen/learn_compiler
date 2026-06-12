# Research: sources/linux/drivers/pci/hotplug/rpaphp.h

## Purpose
This header defines shared types, constants, logging helpers, and function prototypes for the RPA PCI hotplug driver.

## Important APIs and Data Structures
The central data structure is `struct slot`, representing a physical hotplug slot with DRC index, type, power domain, attention state, OF node, PCI bus, hotplug core object, and list linkage. Constants define RTAS sensor/indicator tokens, power and LED states, adapter presence values, slot state values, and `MAX_DRC_NAME_LEN`. The header declares `rpaphp_enable_slot()`, `rpaphp_get_sensor_state()`, `rpaphp_add_slot()`, `rpaphp_check_drc_props()`, slot allocation, registration, and deregistration helpers.

## Control Flow
There is no runtime flow in the header except `to_slot()`, a container conversion from `struct hotplug_slot` to `struct slot`. The declarations define the call graph among `rpaphp_core.c`, `rpaphp_pci.c`, `rpaphp_slot.c`, and `rpadlpar_*`.

## Dependencies
The header depends on `linux/pci.h` and `linux/pci_hotplug.h`. Implementations depend on RTAS, Open Firmware, EEH, PCI bus scanning, and the hotplug core.

## Integration Points
It is the common contract for RPA hotplug and DLPAR files. `rpadlpar_core.c` uses `rpaphp_check_drc_props()` and slot deregistration, while core slot registration uses `rpaphp_hotplug_slot_ops`.

## Risks
The name `EMPTY` is defined both as a sensor value and later as a slot state, relying on identical numeric meaning. Logging macros expand to printk calls and depend on the global `rpaphp_debug`. Slot lifetime is manual and tied to OF node references, so all users must follow allocation/deregistration contracts.

## Test and Build Signals
Build coverage catches prototype drift across the rpaphp sources. Runtime signals are indirect: correct slot registration, sensor reporting, and DLPAR operations depend on this shared structure layout and constants.
