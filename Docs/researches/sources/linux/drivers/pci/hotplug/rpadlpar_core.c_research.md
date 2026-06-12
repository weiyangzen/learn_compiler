# Research: sources/linux/drivers/pci/hotplug/rpadlpar_core.c

## Purpose
This file implements Dynamic Logical Partitioning add/remove of I/O slots on RPA-compliant PPC64 systems. It finds firmware device nodes by DRC name and adds or removes VIO slots, PCI slots, and PHBs at runtime.

## Important APIs and Data Structures
The exported interface from this translation unit is `dlpar_add_slot()` and `dlpar_remove_slot()`, declared in `rpadlpar.h`. It uses a global `rpadlpar_mutex` to serialize changes and local node-type constants for VIO, slot, and PHB. It interacts with `struct device_node`, `struct slot` from `rpaphp.h`, `struct pci_dn`, and `struct pci_controller`.

## Control Flow
Add flow locks the mutex, locates the target node with `find_dlpar_node()`, dispatches by type, and then releases the node reference. VIO add registers a VIO device. PCI slot add creates the PCI bus/device representation below an EADS bridge and registers an rpaphp hotplug slot. PHB add calls `init_phb_dynamic()` and registers a hotplug slot. Remove flow mirrors this: VIO unregisters the device, PHB deregisters hotplug state and calls `remove_phb_dynamic()`, and PCI slot removal deregisters the hotplug slot, removes downstream devices, unmaps I/O space, and removes the bridge device.

## Dependencies
The file depends on PowerPC RTAS DLPAR capability, Open Firmware node traversal, VIO helpers, pSeries PCI bridge helpers, EEH initialization, `rpaphp_check_drc_props()`, `rpaphp_add_slot()`, and `rpaphp_deregister_slot()`. Generic PCI rescan/remove locking protects PCI topology changes.

## Integration Points
`rpadlpar_sysfs.c` invokes `dlpar_add_slot()` and `dlpar_remove_slot()` from user writes. The file integrates with `rpaphp` for hotplug-slot visibility and with platform dynamic PHB and VIO registration code.

## Risks
The code must match DRC names against either legacy DRC properties or `ibm,drc-info`; wrong matching can affect the wrong slot. PCI removal requires correct ordering: hotplug deregistration, child removal, I/O unmap, then bridge removal. Several paths return after partial platform work, so error handling and dynamic PHB cleanup are important review targets.

## Test and Build Signals
Build requires PPC64 RPA DLPAR support and related platform helpers. Runtime signals include successful creation of `/sys/bus/pci/slots/control`, add/remove writes returning byte counts, kernel logs for slot added/removed, and no stale PCI buses, PHBs, or VIO devices after removal.
