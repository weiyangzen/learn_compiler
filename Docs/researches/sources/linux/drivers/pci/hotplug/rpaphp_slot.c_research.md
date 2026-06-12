# Research: sources/linux/drivers/pci/hotplug/rpaphp_slot.c

## Purpose
This file owns allocation, registration, deregistration, and freeing of RPA hotplug slot objects.

## Important APIs and Data Structures
The main APIs are `alloc_slot_struct()`, `dealloc_slot_struct()`, `rpaphp_register_slot()`, and `rpaphp_deregister_slot()`. They operate on `struct slot` from `rpaphp.h`, the global `rpaphp_slot_head`, OF node references, and `struct hotplug_slot`.

## Control Flow
Allocation zeroes a slot, duplicates the DRC name, takes an OF node reference, records DRC index and power domain, and attaches `rpaphp_hotplug_slot_ops`. Registration first checks for duplicate slot names, then scans child nodes to infer the PCI slot number from a matching `ibm,my-drc-index`, registers with `pci_hp_register()`, and links the slot into `rpaphp_slot_head`. Deregistration removes the list entry, deregisters from PCI hotplug, and frees the slot.

## Dependencies
The file depends on Linux allocation helpers, OF reference handling, PCI hotplug registration, `PCI_DN(child)->devfn`, and shared declarations in `rpaphp.h`.

## Integration Points
`rpaphp_core.c` uses these helpers during initial discovery and cleanup. `rpadlpar_core.c` uses deregistration when dynamically removing slots. The hotplug core consumes the registered `hotplug_slot` object.

## Risks
Duplicate prevention is based on slot name only. Registration assumes matching child nodes have valid PCI device-node data. Deregistration frees the slot immediately after `pci_hp_deregister()`, so no external references may remain.

## Test and Build Signals
Build coverage catches `struct slot` layout and callback-table drift. Runtime signals include one sysfs hotplug entry per DRC slot, duplicate registration returning `-EAGAIN`, and no leaked OF references or slot objects after deregistration.
