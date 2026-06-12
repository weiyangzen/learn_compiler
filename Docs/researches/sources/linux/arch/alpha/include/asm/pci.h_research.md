# Research: sources/linux/arch/alpha/include/asm/pci.h

## Purpose
Defines the Alpha PCI hose abstraction and architecture-specific PCI legacy access contracts used by chipset code and generic PCI layers.

## Important APIs/Data Structures
- Key callable entry points: `pci_proc_domain`.
- Important data structures: `pci_iommu_arena, page, pci_controller, pci_bus, resource, vm_area_struct`.
- Important enums: `pci_mmap_state`.
- Important macros/constants: `__ALPHA_PCI_H, pcibios_assign_all_busses, PCIBIOS_MIN_IO, PCIBIOS_MIN_MEM, pci_domain_nr, IOBASE_HOSE, IOBASE_SPARSE_MEM, IOBASE_DENSE_MEM`.

## Control Flow
- Mostly header-driven control flow: callers enter through inline helpers such as `pci_proc_domain` and the logic expands at compile time.
- Macro definitions such as `__ALPHA_PCI_H, pcibios_assign_all_busses, PCIBIOS_MIN_IO, PCIBIOS_MIN_MEM` steer compile-time selection, calling conventions, or ABI-visible constants.

## Dependencies
- Includes `linux/spinlock.h`.
- Includes `linux/dma-mapping.h`.
- Includes `linux/scatterlist.h`.
- Includes `asm/machvec.h`.

## Integration Points
- Integrated through Alpha kernel code that includes this header, plus generic subsystems expecting arch hooks or constants.

## Risks
- Much of the behavior is compile-time encoded in macros such as `__ALPHA_PCI_H, pcibios_assign_all_busses, PCIBIOS_MIN_IO`, so misuse tends to fail indirectly in callers rather than locally.

## Test/Build Signals
- Primary build signal is successful inclusion/compilation in an Alpha kernel configuration; there are no file-local unit tests in the listed source set.
