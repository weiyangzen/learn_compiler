# Research: sources/linux/drivers/pci/hotplug/cpqphp_pci.c

## Purpose

This file contains the Compaq hotplug driver's PCI configuration, scanning, resource discovery, resource accounting, replacement validation, and kernel PCI-device add/remove helpers. It bridges the driver's legacy `pci_func` model to the Linux PCI core.

## Important APIs/Data Structures

- Public APIs include `cpqhp_configure_device()`, `cpqhp_unconfigure_device()`, `cpqhp_set_irq()`, `cpqhp_get_bus_dev()`, `cpqhp_save_config()`, `cpqhp_save_slot_config()`, `cpqhp_save_base_addr_length()`, `cpqhp_save_used_resources()`, `cpqhp_configure_board()`, `cpqhp_valid_replace()`, `cpqhp_find_available_resources()`, `cpqhp_return_board_resources()`, `cpqhp_destroy_resource_list()`, and `cpqhp_destroy_board_resources()`.
- `cpqhp_nic_irq`, `cpqhp_disk_irq`, and `unused_IRQ` hold legacy IRQ selection state from the Hotplug Resource Table.
- `detect_HRT_floating_pointer()` locates the `$HRT` firmware table in the mapped ROM.
- `struct pci_func` snapshots config space, BAR lengths/types, resources, and associated `struct pci_dev`.
- `struct pci_resource` lists represent free and assigned I/O, memory, prefetchable memory, and bus-number ranges.

## Control Flow

Device configuration uses `pci_lock_rescan_remove()`, finds or scans the relevant PCI device, adds it to the PCI core, and, for bridges, calls `pci_hp_add_bridge()` and adds subordinate devices. Unconfiguration scans all functions for a device number and removes matching kernel PCI devices.

Configuration-save routines walk hotplug or subordinate buses, create `pci_func` nodes, recurse behind bridges, save config-space dwords, and keep `pci_dev` references only transiently. Replacement support saves BAR lengths, checks that vendor/device/class/subsystem and BAR requirements match the saved board, and restores saved config space in reverse order so command registers are programmed last.

Resource discovery locates `$HRT`, derives default unused IRQs, loads optional NVRAM state, and walks `slot_rt` records. It places resources from empty slots into controller free lists and resources from occupied slots into matching `pci_func` lists, then sorts and combines each free list.

## Dependencies

- Compaq shared structures and list helpers from `cpqphp.h`.
- Optional NVRAM loader from `cpqphp_nvram.h`.
- Linux PCI core scanning/removal APIs, `pci_lock_rescan_remove()`, `pci_hp_add_bridge()`, and x86 BIOS IRQ routing through `pcibios_set_irq_routing()`.
- Firmware `$HRT` table layout definitions from `cpqphp.h`.

## Integration Points

- Called by `cpqphp_core.c` during probe to save initial configuration and discover hot-add resources.
- Called by `cpqphp_ctrl.c` during add/remove to configure PCI devices, validate replacements, save/remove resources, and return free ranges.
- Exposes IRQ defaults used by `configure_new_function()` in `cpqphp_ctrl.c`.
- Integrates with the kernel PCI device model after controller hardware has powered and connected a slot.

## Risks

- Many routines temporarily mutate `ctrl->pci_bus->number`; misuse or concurrent access can target wrong buses.
- `cpqhp_set_irq()` allocates fake PCI objects and programs x86 ELCR/PIRQ state only in legacy mode, making behavior platform-specific.
- `PCI_ScanBusForNonBridge()` explicitly warns that bridge scan recursion is not implemented.
- BAR probing writes all ones into config registers; callers must ensure devices are disabled or safe for probing.
- Resource discovery mixes firmware-provided, NVRAM-restored, free, and occupied ranges; duplicate or stale entries can produce incorrect allocations.
- Several paths allocate resource nodes and return early on later failures, relying on broader cleanup to avoid leaks.

## Test/Build Signals

- Build signal: this file must link with both controller logic and optional NVRAM stubs/implementation.
- Probe signal: `$HRT` discovery should log unused IRQs, resource table entries, and populated versus free slot resources.
- Hot-add signal: after `cpqhp_configure_device()`, `pci_get_domain_bus_and_slot()` should find the device and bridge children should be visible when present.
- Replacement signal: `cpqhp_valid_replace()` should reject mismatched vendor/device/class/subsystem or BAR lengths.
- Removal signal: `cpqhp_unconfigure_device()` should remove all functions under the target device number from the PCI core.
