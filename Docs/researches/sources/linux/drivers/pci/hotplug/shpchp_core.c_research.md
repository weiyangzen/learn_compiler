# Research: sources/linux/drivers/pci/hotplug/shpchp_core.c

## Purpose
This file implements the PCI driver registration and hotplug-core slot registration for Standard Hot Plug Controller bridges.

## Important APIs and Data Structures
It defines module parameters `shpchp_poll_mode` and `shpchp_poll_time`, a `pci_driver` named `shpchp`, and the `shpchp_hotplug_slot_ops` callback table. It allocates `struct controller` and per-slot `struct slot` objects.

## Control Flow
Driver probe checks SHPC capability or AMD GOLAM special case, yields to firmware if ACPI owns hotplug control, allocates a controller, initializes hardware with `shpc_init()`, registers slots with `init_slots()`, and creates the controller sysfs file. Remove clears `shpc_managed`, removes sysfs files, releases the controller, and frees it. Slot operations are thin wrappers that convert from `hotplug_slot` to `struct slot`, call policy functions, and maintain fallback cached status values.

## Dependencies
The file depends on the PCI driver core, ACPI hotplug ownership arbitration, `shpchp_hpc.c` hardware initialization, `shpchp_ctrl.c` enable/disable policy, `shpchp_sysfs.c`, and PCI hotplug registration.

## Integration Points
It is the module entry point for SHPC. It binds to normal PCI-to-PCI bridges, initializes controller resources, and publishes per-slot sysfs hotplug entries. `pdev->shpc_managed` signals management by this driver.

## Risks
Probe cleanup paths must not double-clean slots or controller resources. `shpc_remove()` relies on `shpchp_release_ctlr()` also cleaning slots. Firmware ownership checks are critical to avoid Linux and ACPI both controlling the same hotplug hardware.

## Test and Build Signals
Build coverage requires SHPC hotplug configuration. Runtime signals include successful probe on SHPC-capable bridges, no probe when ACPI owns control, correct slot sysfs entries, and clean unload without leaked workqueues or IRQs.
