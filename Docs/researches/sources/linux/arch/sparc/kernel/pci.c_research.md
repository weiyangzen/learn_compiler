# Research: sources/linux/arch/sparc/kernel/pci.c

## Purpose
This file implements the main sparc64 PCI enumeration and platform glue. It provides safe config-space poke helpers, OF-driven PCI device and bridge discovery, sysfs/proc-facing address translation behavior, legacy VGA resource claiming, MSI hooks, and slot-name exposure.

## Important APIs and Data Structures
- Global PBM list anchor: `pci_pbm_root` and PBM numbering state.
- Config-space poke helpers: `pci_config_read8/16/32()` and `pci_config_write8/16/32()`.
- OF enumeration helpers: `pci_parse_of_addrs()`, `of_create_pci_dev()`, `of_scan_pci_bridge()`, `pci_of_scan_bus()`, `pci_scan_one_pbm()`.
- Resource and user-view helpers: `pci_iobar_pfn()`, `pci_domain_nr()`, `pci_resource_to_user()`, `pci_claim_bus_resources()`.
- MSI hooks: `arch_setup_msi_irq()` and `arch_teardown_msi_irq()`.
- Sysfs slot/firmware path support: `show_pciobppath_attr()`, `of_pci_slot_init()`.

## Control Flow
Low-level config accesses serialize on `pci_poke_lock`, mark `pci_poke_in_progress`, perform physical-bypass loads/stores, and rely on external fault handling to set `pci_poke_faulted` on bus errors. Enumeration begins from a PBM in `pci_scan_one_pbm()`, which creates the root bus from pre-populated host-controller windows and then recursively walks child OF nodes with `pci_of_scan_bus()`.

`of_create_pci_dev()` constructs each `pci_dev`, copies host-controller archdata, reads live class/revision values, assigns IRQs/resources from OF properties, and adds the device to the PCI core. `of_scan_pci_bridge()` handles subordinate buses, including special fake-range handling for `SUNW,simba` bridges and guards against bogus empty PCIe range sizes. After enumeration, the code registers per-device firmware-path sysfs files, claims bridge/device resources, adds devices, and later exposes slot names either through `physical-slot#` or `slot-names`.

## Dependencies
- SPARC PBM host-controller abstraction from `pci_impl.h`.
- Generic PCI, MSI, OF, sysfs, and resource-management layers.
- SPARC physical-bypass load/store semantics and fault handling around config pokes.

## Integration Points
- Host-controller drivers populate `struct pci_pbm_info` and call `pci_scan_one_pbm()`.
- OF platform-device infrastructure supplies the underlying host-controller `platform_device` and child-node metadata.
- NUMA, MSI, SR-IOV, and user-visible resource reporting all hook into generic PCI core entry points through this file.

## Risks
- Config-poke fault recovery is split across this file and external trap handling, so error paths are inherently subtle.
- OF-based device duplication quirks are explicitly worked around, which suggests firmware inconsistency is common.
- Resource interpretation mixes raw PCI bus addresses, translated host resources, and user-visible bus addresses; incorrect conversion would break mmap or resource files.

## Test/Build Signals
- `subsys_initcall(pcibios_init)` sets default cache-line size, and `device_initcall(of_pci_slot_init)` publishes slot names later.
- Several exported symbols (`pci_domain_nr()`, `pcibus_to_node()`) indicate external dependencies.
- Successful PBM scan logs, sysfs `obppath`, and accurate device resources/IRQs are the main runtime validation signals.
