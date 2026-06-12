# Research: sources/linux/drivers/pci/setup-res.c

## Purpose
This file contains per-device PCI resource operations: updating BAR registers, claiming resources in the global resource tree, assigning individual resources, reverting to firmware addresses on failure, releasing resources, disabling bridge windows, and enabling I/O or memory decode bits.

## Important APIs and Data Structures
- `pci_std_update_resource()` writes normal BARs and ROM BARs from `struct resource`.
- `pci_update_resource()` also delegates SR-IOV resources to `pci_iov_update_resource()`.
- `pci_claim_resource()` inserts an assigned resource under a compatible parent window.
- `pci_align_resource()` and weak `pcibios_align_resource()` compute allocation alignment.
- `pci_assign_resource()`, `pci_reassign_resource()`, and `pci_release_resource()` mutate resource assignment state.
- `pci_enable_resources()` validates requested BARs and updates `PCI_COMMAND` I/O and memory enable bits.

## Control Flow
BAR updating skips virtual functions, unimplemented/unset/fixed resources, converts CPU resources to bus regions, computes register masks, optionally disables memory decoding while updating 64-bit BAR halves, writes the low and high BAR dwords, and verifies readback. Assignment marks a resource unset, computes alignment, searches current and transparent parent buses, optionally falls back to firmware BAR addresses, clears unset/start-align flags, and updates hardware for non-bridge BARs.

Claiming finds a compatible bridge/root parent and inserts the resource, marking it unset on missing parent or conflict. Release removes the resource from its parent, rewrites its range to size-only form, and marks it unset. Enabling resources checks required BARs are assigned and claimed before setting `PCI_COMMAND_IO` or `PCI_COMMAND_MEMORY`.

## Dependencies
The file depends on resource tree APIs, PCI config accessors, `pcibios_resource_to_bus()`, `pci_bus_alloc_resource()`, SR-IOV resource helpers, bridge-window predicates, ROM flag definitions, and architecture-provided `pcibios_retrieve_fw_addr()` where available.

## Integration Points
`setup-bus.c` calls these helpers while sizing and assigning entire bus hierarchies. Device enable paths call `pci_enable_resources()`. SR-IOV and ROM paths rely on the optional-resource behavior shared with the bus allocator.

## Risks
Non-atomic 64-bit BAR updates can transiently route overlapping ranges; the code mitigates this only when memory decoding can be disabled. Firmware address fallback is architecture-dependent and may fail behind bridges without matching windows. Marking conflicted resources `IORESOURCE_UNSET` changes later allocator behavior. Incorrect optional-resource checks could enable devices with unusable BARs.

## Test/Build Signals
Builds as PCI core code. Runtime signals include BAR assignment/update logs, conflict messages from `pci_claim_resource()`, successful enable of device command bits, firmware-address fallback logs, and correct behavior on devices with ROM BAR overlap, fixed resources, SR-IOV BARs, and 64-bit BARs.
