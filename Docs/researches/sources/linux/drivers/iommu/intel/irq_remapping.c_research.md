# Research: sources/linux/drivers/iommu/intel/irq_remapping.c

## Purpose
Implements Intel VT-d interrupt remapping for x86, including IRTE allocation, interrupt-remapping table setup, IOAPIC/HPET/Pci MSI source validation, x2APIC/EIM enablement, posted MSI support, IRQ domain integration, and DRHD hotplug handling.

## Important APIs/Data Structures
Key local structures are `ioapic_scope`, `hpet_scope`, `irq_2_iommu`, and `intel_ir_data`. Exported or externally consumed entry points include `intel_irq_remap_ops`, `intel_irq_remap_add_device()`, and `dmar_ir_hotplug()`. Core helpers include `alloc_irte()`, `modify_irte()`, `clear_entries()`, `intel_setup_irq_remapping()`, `iommu_set_irq_remapping()`, `iommu_enable_irq_remapping()`, and `intel_irq_remapping_alloc()`.

## Control Flow
Boot preparation parses DMAR scopes, verifies all relevant IOMMUs support interrupt remapping, chooses x2APIC/EIM mode, allocates IR tables and IRQ domains, then programs IRTA and enables remapping. IRQ allocation asks the parent vector domain for vectors, allocates one or more IRTE slots, prepares source IDs based on IOAPIC/HPET/MSI type, and stores a remapped MSI message. Runtime affinity changes update the cached IRTE and call `modify_irte()` to atomically rewrite the hardware entry and flush IEC. Disable/hot-remove clears hardware enablement and tears down tables only when IRTE bitmap state permits it.

## Dependencies
Depends on Intel IOMMU internals from `iommu.h`, generic `irqdomain`, MSI parent APIs, ACPI DMAR parsing, x86 APIC/vector code, queued invalidation, `iommu-pages.h`, and PCI alias walking.

## Integration Points
Registers through `intel_irq_remap_ops` for arch IRQ-remapping setup. Creates per-IOMMU MSI parent domains with `msi_create_parent_irq_domain()`. PCI device notification uses `dev_set_msi_domain()` to route MSIs through the remapping domain. Posted interrupt support integrates with `posted_msi_pi_desc` and `irq_set_vcpu_affinity`.

## Risks
IRTE updates require strict locking and cache invalidation ordering. Source-ID validation must handle aliases and broken firmware. Posted IRTE updates rely on 128-bit compare-exchange support. This subset contains apparent textual defects such as a duplicate `struct dmar_drhd_unit *drhd` in `map_dev_to_ir()`, a duplicated `intel_setup_irq_remapping()` signature, a duplicated affinity condition, and repeated `return -ENOSPC;`, which are build risks in this checkout.

## Test/Build Signals
Covered indirectly by x86 boot on VT-d platforms, MSI/IOAPIC/HPET interrupt delivery, x2APIC mode, kdump IR table copy, posted MSI paths, and DRHD hotplug. Build requires x86 IRQ remapping, Intel IOMMU, DMAR, MSI, and optional `CONFIG_X86_POSTED_MSI`.
