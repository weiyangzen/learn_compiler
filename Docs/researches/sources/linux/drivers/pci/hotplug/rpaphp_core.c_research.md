# Research: sources/linux/drivers/pci/hotplug/rpaphp_core.c

## Purpose
This file implements the core RPA PCI hotplug driver for PPC64 platforms. It discovers hotpluggable PCI slots from firmware DRC properties, registers them with the PCI hotplug core, and provides hotplug slot operations.

## Important APIs and Data Structures
It exports `rpaphp_slot_head` and `rpaphp_check_drc_props()`, and exports `rpaphp_add_slot()` for DLPAR use. The hotplug operations table `rpaphp_hotplug_slot_ops` maps sysfs operations to enable, disable, attention, power, and adapter status handlers. It works with `struct slot` from `rpaphp.h` and Open Firmware DRC property formats, including both legacy `ibm,drc-*` arrays and `ibm,drc-info`.

## Control Flow
Module init iterates all OF nodes named `pci` and calls `rpaphp_add_slot()`. Slot discovery checks whether a PCI node contains hotpluggable DRC entries, allocates `struct slot` objects, enables them to determine current state, and registers them. Enable checks sensor state; if an adapter is present, it initializes EEH data, locks PCI rescan/remove, adds devices on the bus, and sets the slot configured. Disable removes devices under the bus and marks the slot not configured.

## Dependencies
The file depends on Open Firmware property parsing, RTAS indicator and power calls, EEH initialization, PowerPC PCI bridge data, PCI hotplug registration, and generic PCI add/remove helpers. It calls into `rpaphp_pci.c` for sensor and initial slot enable logic and into `rpaphp_slot.c` for allocation and registration.

## Integration Points
It is used at boot/module load to register firmware-described slots and by `rpadlpar_core.c` when slots or PHBs are dynamically added or removed. It exposes hotplug slot operations to the generic PCI hotplug sysfs interface.

## Risks
DRC parsing has two firmware formats and string/index correlation must be exact. `rpaphp_drc_add_slot()` reports only the last loop result, so earlier failures can be masked. Device removal and addition rely on global PCI rescan/remove locking. Slot speed inference is table-driven from DRC type and may become stale for new platform encodings.

## Test and Build Signals
Build requires PPC64 RPA hotplug support. Runtime signals include module load discovery logs, correct `/sys/bus/pci/slots` entries, attention LED control via RTAS, valid power and adapter status, and successful hot-add/hot-remove on RPA systems.
