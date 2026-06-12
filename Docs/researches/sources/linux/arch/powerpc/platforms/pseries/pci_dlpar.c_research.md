# Research: sources/linux/arch/powerpc/platforms/pseries/pci_dlpar.c

## Purpose
This file handles dynamic addition and removal of PCI host bridges on pseries during DLPAR or EEH-style recovery flows. It is the narrow glue between newly attached OF PHB nodes and the standard PCI, IOMMU, MSI, and EEH subsystems.

## Important APIs/Data Structures
- `init_phb_dynamic()`: allocates and initializes a `struct pci_controller` for a newly attached PHB node.
- `remove_phb_dynamic()`: tears down the root bus and associated resources for an empty PHB.
- External integrations include `rtas_setup_phb()`, `pci_devs_phb_init_dynamic()`, `pseries_msi_allocate_domains()`, `ppc_iommu_register_device()`, and EEH PHB/device creation helpers.

## Control Flow
On hot-add, `init_phb_dynamic()` updates NUMA-node state if needed, allocates the controller, initializes RTAS/OF ranges, sets `pseries_pci_controller_ops`, creates PCI-device-node metadata, registers MSI and IOMMU state, builds EEH state, scans the PHB, and finishes bus addition. On hot-remove, `remove_phb_dynamic()` first refuses nonempty root buses, unmaps I/O space if present, unregisters IOMMU/MSI state, removes the PCI bus and bridge device, releases resources, and relies on the deferred host-bridge release callback installed by `pseries_root_bridge_prepare()` to free controller memory.

## Dependencies
It depends on OF device nodes, NUMA registration helpers, pseries PCI controller ops, MSI/IOMMU registration code, and EEH support. The teardown path also depends on the generic PCI core's bus-removal sequencing.

## Integration Points
These functions are exported with `EXPORT_SYMBOL_GPL`, so they are intended to be called from other pseries hotplug or recovery code rather than only locally. They are part of the DLPAR PCI lifecycle alongside the broader OF reconfiguration and hotplug event handlers elsewhere in the platform code.

## Risks
Removal assumes all child devices are already gone; otherwise it returns `-EBUSY`. Resource ordering is delicate because the bus is detached before deferred free occurs, and misuse could leak or prematurely free PHB structures. NUMA registration on add is best-effort and logs but does not fail the whole flow.

## Test/Build Signals
The export markers are a strong integration signal. Runtime visibility is mainly debug/error logging during add/remove and successful hotplug behavior through the PCI core. There are no local tests; real validation is DLPAR PHB add/remove on supported pseries hardware or a close PHYP environment.
