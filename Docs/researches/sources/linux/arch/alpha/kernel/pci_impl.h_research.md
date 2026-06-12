# Research: sources/linux/arch/alpha/kernel/pci_impl.h

## Purpose
This header defines the internal Alpha PCI support contract: default IO/MEM base policies, bridge interrupt-swizzle helpers, the `pci_iommu_arena` structure, SRM-save configuration toggles, hose globals, and common helper prototypes used by chipset-specific PCI bring-up code.

## Important APIs/Data Structures
- Address-placement constants such as `DEFAULT_IO_BASE`, `DEFAULT_MEM_BASE`, `CIA_DEFAULT_MEM_BASE`, `IRONGATE_DEFAULT_MEM_BASE`, and `DEFAULT_AGP_APER_SIZE`.
- `COMMON_TABLE_LOOKUP`: helper macro for table-driven interrupt mapping on single-bus systems.
- `struct pci_iommu_arena`: tracks hose pointer, PTE table, DMA base, arena size, next entry, and alignment granularity.
- IOMMU constants `IOMMU_INVALID_PTE` and `IOMMU_RESERVED_PTE`.
- Conditional SRM restore declarations/macros around `pci_restore_srm_config()`.
- Prototypes for hose allocation, IOMMU arena construction/bind/release, and generic PCI initialization.

## Control Flow
The header is declarative. Chipset files include it to allocate hoses/resources, create SG arenas, pick default address-space bases, and reuse the common interrupt-swizzle macro. The compile-time `ALPHA_RESTORE_SRM_SETUP` logic decides whether `pci_restore_srm_config()` is a real function or a no-op macro based on kernel configuration.

## Dependencies
- Depends on generic PCI and memory-management types such as `struct pci_dev`, `struct pci_controller`, `struct resource`, and `struct page`.
- Consumed by `pci.c` and multiple chipset-specific core-logic files in the Alpha PCI stack.

## Integration Points
- Serves as the common include for Alpha PCI host-bridge code.
- The `pci_iommu_arena` definition is shared by DMA window setup code in files like `core_tsunami.c` and `core_wildfire.c`.
- The declared helpers connect chipset bring-up to generic PCI enumeration in `pci.c`.

## Risks
- The default base constants encode board-specific and chipset-specific historical constraints; changing them can reintroduce firmware/legacy device conflicts.
- `COMMON_TABLE_LOOKUP` expects specific local variable names (`slot`, `pin`, `min_idsel`, `max_idsel`, `irqs_per_slot`, `irq_tab`) in the caller’s scope.
- The header mixes policy constants, structure definitions, and compile-time feature toggles, so changes can affect many unrelated PCI paths.

## Test/Build Signals
- Build signals: compilation of Alpha PCI host-bridge code validates that all declared helper signatures and constants still match implementation expectations.
- Runtime signals are indirect: correct resource placement, DMA arena behavior, and PCI IRQ mapping depend on this header’s definitions.
- No tests exist in the header.
