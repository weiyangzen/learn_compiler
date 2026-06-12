# Research: sources/linux/arch/powerpc/kernel/pci_dn.c

## Purpose
This file manages PowerPC PCI firmware metadata objects (`struct pci_dn`) that tie PCI devices and buses back to device-tree nodes, PHBs, EEH state, and SR-IOV virtual-function metadata. It provides fast lookup paths from `pci_dev`/bus/devfn to firmware data and handles dynamic creation/removal of those objects.

## Important APIs/Data Structures
- `struct pci_dn`: per-device/per-bridge firmware metadata carrying `phb`, `parent`, `busno`, `devfn`, IDs, flags, EEH pointer, and child links.
- `pci_get_pdn_by_devfn()`, `pci_get_pdn()`: main lookup APIs.
- `pci_add_device_node_info()`, `pci_remove_device_node_info()`: create/remove `pci_dn` for a DT node.
- `pci_traverse_device_nodes()`: depth-first traversal over a PCI-shaped device-tree subtree.
- `pci_devs_phb_init_dynamic()`: populates `pci_dn` objects for a PHB and descendants.
- SR-IOV helpers:
  - `add_sriov_vf_pdns()`
  - `remove_sriov_vf_pdns()`
- EEH helper: `eeh_dev_init()`.
- Early PCI fixup: `pci_dev_pdn_setup()` registered with `DECLARE_PCI_FIXUP_EARLY`.

## Control Flow
- Lookup paths first prefer fast associations:
  - `pdev->dev.archdata.pci_data`
  - `pci_device_to_OF_node(pdev)` / `PCI_DN(dn)`
- If absent, `pci_get_pdn*()` falls back to parent bridge firmware metadata and walks `parent->child_list` matching `busno` and `devfn`. This is how VFs without OF nodes are found.
- `pci_add_device_node_info()` allocates and fills a `pci_dn`, binds it to `dn->data`, records bus/devfn and IDs from OF properties, creates an `eeh_dev` when enabled, and links it into the parent `pci_dn` child list.
- `pci_remove_device_node_info()` unlinks the `pci_dn`, detaches EEH linkage, then either:
  - marks the object dead if a live `pci_dev` still exists for that slot, deferring free to `pcibios_release_device()`
  - or frees it immediately if no `pci_dev` exists.
- `pci_devs_phb_init_dynamic()` creates a synthetic `pci_dn` for the PHB itself, stores it in `phb->pci_data`, then traverses child DT nodes and adds `pci_dn` objects for each.
- SR-IOV support marks the PF `pci_dn` with `PCI_DN_FLAG_IOV_VF`, allocates one child `pci_dn` per possible VF, and creates/removes associated EEH state with matching lifetime.

## Dependencies
- OF layer: node properties, parent traversal, `dn->data`.
- PCI core: `pci_get_domain_bus_and_slot()`, `pci_sriov_get_totalvfs()`, `pci_iov_virtfn_bus()`, `pci_iov_virtfn_devfn()`.
- PowerPC PCI bridge metadata: `struct pci_controller`, `PCI_DN()`, `pci_bus_to_OF_node()`.
- EEH subsystem when `CONFIG_EEH` is enabled: `struct eeh_dev`, `eeh_pe_tree_remove()`.

## Integration Points
- Used by `pci-hotplug.c` for deferred `pci_dn` lifetime management.
- Supports `pci_64.c` pmac OF-node lookup and any code that derives PHB/bus information from OF handles.
- Makes EEH state hang off the same metadata graph used for PCI enumeration and hotplug.
- The early PCI fixup ensures every `pci_dev` gets a cached `pci_dn` pointer if possible, speeding later lookups.

## Risks
- Metadata lifetime is split across OF nodes, `pci_dev`, and EEH objects; incorrect dead-flag handling can cause leaks or stale pointers.
- VF metadata is allocated for `totalvfs`, not only enabled VFs, so cleanup and EEH synchronization must stay precise.
- `pci_traverse_device_nodes()` assumes PCI/non-PCI siblings are grouped in a way that allows early pruning for performance; unexpected firmware layouts could cause skipped nodes.

## Test/Build Signals
- Build signals: exported lookup/add/remove/traversal symbols and an early PCI fixup declaration.
- Runtime signals:
  - hotplug remove/add flows should exercise dead `pci_dn` deferral
  - SR-IOV PF enable/disable should create and tear down VF `pci_dn` and EEH state
  - EEH-enabled builds can validate that `pdn->edev` stays coherent across device removal and reprobe.
