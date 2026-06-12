# Research: sources/linux/drivers/pci/hotplug/shpchp_pci.c

## Purpose
This file handles PCI enumeration and removal for a single SHPC-controlled slot.

## Important APIs and Data Structures
The two public internal APIs are `shpchp_configure_device(struct slot *p_slot)` and `shpchp_unconfigure_device(struct slot *p_slot)`. They use `struct slot`, `struct controller`, the controller bridge device, and the subordinate bus.

## Control Flow
Configure takes the PCI rescan/remove lock, rejects an existing device at the slot's device number, scans the slot, registers any downstream bridges at that slot, assigns bridge resources, configures PCIe bus settings, and adds devices. Unconfigure takes the same lock, iterates subordinate devices, removes only those whose slot number matches `p_slot->device`, and drops temporary references.

## Dependencies
The file depends on generic PCI scan/remove/resource APIs, `../pci.h`, and SHPC slot metadata from `shpchp.h`.

## Integration Points
`shpchp_ctrl.c` calls configure after the hardware slot has been powered and enabled, and calls unconfigure before disabling the slot. Bridge resource assignment integrates hot-added bridges with the wider PCI topology.

## Risks
The code assumes all functions for a slot share the same PCI slot number and should be removed together. It does not release a reset lock like pciehp because SHPC has a different state model. Resource assignment failures are not directly surfaced after `pci_assign_unassigned_bridge_resources()`.

## Test and Build Signals
Runtime signals include hot-add creating devices only under the target slot, hot-remove removing all functions under that slot, proper bridge handling for downstream buses, and no duplicate-device add when firmware already enumerated the slot.
