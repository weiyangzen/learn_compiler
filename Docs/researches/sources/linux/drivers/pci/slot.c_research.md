# Research: sources/linux/drivers/pci/slot.c

## Purpose
This file implements first-class PCI slot objects under `/sys/bus/pci/slots`. It manages slot naming, sysfs attributes, reference counting, association between `struct pci_slot` and `struct pci_dev`, and hotplug-driver slot creation/destruction.

## Important APIs and Data Structures
- `pci_slots_kset` is the global sysfs kset for PCI slots.
- `pci_slot_ktype` provides sysfs operations, release callback, and default attribute groups.
- Default attributes expose `address`, `max_bus_speed`, and `cur_bus_speed`.
- `make_slot_name()` creates unique names by appending numeric suffixes.
- `pci_dev_assign_slot()` attaches a device to an existing slot object.
- `pci_create_slot()` creates or reuses a slot and is exported to hotplug code.
- `pci_destroy_slot()` drops a slot reference.

## Control Flow
Initialization creates the `slots` kset under the PCI bus kset. Creating a slot takes `pci_slot_mutex`, optionally reuses an existing slot for the bus/slot tuple, allows hotplug drivers to rename unclaimed slots, allocates a new object otherwise, adds it to the bus slot list and sysfs, then assigns matching devices on that bus. Destruction only drops the kobject reference; `pci_slot_release()` clears device back-pointers, removes the slot from the list, drops the bus reference, and frees memory.

## Dependencies
The file depends on kobject/kset sysfs infrastructure, `pci_bus_sem` for walking bus devices, `pci_slot_mutex` and bus slot lists from PCI core state, PCI speed string helpers, and optional `ARCH_PCI_SLOT_GROUPS`.

## Integration Points
PCI hotplug drivers call `pci_create_slot()` and `pci_destroy_slot()`. PCI device setup calls `pci_dev_assign_slot()` so `struct pci_dev` points at the physical slot. Userspace consumes the stable `/sys/bus/pci/slots/<name>/` ABI.

## Risks
Slot name deduplication must avoid firmware-provided duplicate sysfs names. Placeholder slots (`slot_nr == -1`) and bus-wide slots (`PCI_SLOT_ALL_DEVICES`) have special matching/ABI behavior. Release clears `dev->slot` while holding `pci_bus_sem`, so lock ordering with slot mutex and PCI bus updates matters.

## Test/Build Signals
Build coverage requires PCI sysfs support. Runtime signals include correct creation of `/sys/bus/pci/slots`, unique names for duplicate firmware slots, accurate `address` formatting for normal, placeholder, and bus-wide slots, and no stale `dev->slot` pointers after hotplug removal.
