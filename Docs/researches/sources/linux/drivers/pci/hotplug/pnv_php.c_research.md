# Research: sources/linux/drivers/pci/hotplug/pnv_php.c

## Purpose
This file implements PCI hotplug for PowerPC PowerNV systems using OPAL firmware services. It registers OpenPOWER slots, manages firmware power state, dynamically attaches and detaches device-tree children, handles surprise hotplug interrupts, and coordinates with EEH error isolation.

## Important APIs and Data Structures
Important APIs include `pnv_php_find_slot()`, exported for other PowerNV code, and `pnv_php_set_slot_power_state()`, exported for firmware-driven slot power transitions. The main private structures are `struct pnv_php_slot` from platform headers and local `struct pnv_php_event`. Slots are kept in `pnv_php_slot_list` or nested `children` lists protected by `pnv_php_lock` and lifetime-managed by `kref`.

## Control Flow
Initialization scans compatible PHB nodes and calls `pnv_php_register()` or `pnv_php_register_one()`. Registration validates device-tree properties, allocates a slot, registers it with `pci_hp_register()`, attempts initial enable, and optionally enables surprise hotplug IRQs. Slot enable checks presence and power via OPAL, powers on through `pnv_php_activate_slot()` if needed, rescans PCI devices, and recursively registers child slots. Slot disable disables downstream hotplug IRQs, removes child devices, unregisters child slots, powers the slot off, and removes dynamic device-tree state.

## Dependencies
The file depends on OPAL calls such as `pnv_pci_get_slot_id()`, `pnv_pci_get_device_tree()`, `pnv_pci_set_power_state()`, and presence/power queries. It also depends on OF changesets, flattened device tree unflattening, PCI hotplug core, PCI resource scanning, MSI/MSI-X APIs, PCIe slot registers, and EEH PE isolation/unfreeze helpers.

## Integration Points
It bridges firmware slot operations to Linux PCI hotplug and the live Open Firmware tree. It integrates with PCI bus rescans, sysfs hotplug slots, IRQ delivery through MSI-X/MSI/INTx, and EEH state transitions for surprise removal.

## Risks
Device-tree add/remove is delicate because nodes may come from boot memblock or changesets and must be detached without freeing the wrong memory. Interrupt handling must distinguish link change from presence change, including broken PDC slots. Surprise removal can freeze upstream PEs; failure to thaw them can prevent further detection. Firmware activation failure may require PHB reset retries.

## Test and Build Signals
Build coverage is PowerNV PCI hotplug. Runtime signals include slot registration logs, OPAL power-state success, child device-tree population, successful PCI rescan after insert, IRQ delivery for surprise insert/remove, and EEH recovery after surprise removal without lost future interrupts.
