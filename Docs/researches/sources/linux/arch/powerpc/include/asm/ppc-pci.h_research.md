# Research: sources/linux/arch/powerpc/include/asm/ppc-pci.h

## Purpose
Defines shared PowerPC PCI support declarations for OF-based PHB discovery, RTAS-backed config-space access, EEH integration, and optional IOMMU/hotplug helpers.

## Important APIs/data structures
Public symbols include `isa_io_base`, `hose_list`, and `isa_bridge_pcidev`, BUID helper macros, device-node traversal via `pci_traverse_device_nodes()`, PHB setup helpers, RTAS config-space accessors, and optional EEH/IOMMU support hooks. The header also provides config-guarded stubs for `ppc_iommu_register_device()`, `ppc_iommu_unregister_device()`, and `uli_init()`.

## Control flow
Platform PCI initialization discovers PHBs and device nodes, initializes config tokens, sets up RTAS-backed buses, and optionally registers the PHB with PPC IOMMU infrastructure. On EEH-enabled builds, recovery and sysfs helpers extend the same device lifecycle; on minimal builds, the API surface collapses to stubs.

## Dependencies
This is a kernel-only interface layered on Linux PCI core types, PowerPC PCI bridge definitions, RTAS support, OF device nodes, and optional EEH/IOMMU subsystems. The header’s behavior changes materially with `CONFIG_PCI`, `CONFIG_EEH`, `CONFIG_IOMMU_API`, and platform selects.

## Integration points
It connects generic PCI enumeration to PowerPC-specific firmware and error-recovery mechanisms. Consumers include PHB setup code, RTAS-backed config-space paths, EEH recovery logic, and board-specific device initialization such as ULI southbridge support.

## Risks
Large portions of the interface disappear behind config guards, so it is easy for call sites to accidentally depend on behavior that only exists on some platform families. RTAS, OF, EEH, and IOMMU state must also agree on PHB identity and bus topology, making cross-layer mismatches costly.

## Test/build signals
Build confidence comes from compiling PCI-enabled and PCI-disabled kernels, with and without EEH and IOMMU support. Runtime signals include successful PHB setup, config-space reads and writes, and correct recovery behavior when EEH-enabled hardware injects or encounters PCI faults.
