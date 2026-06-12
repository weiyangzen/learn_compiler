# Research: sources/linux/drivers/pci/msi/irqdomain.c

## Purpose

This file connects PCI MSI and MSI-X allocation to the Linux irqdomain/MSI-domain infrastructure. It chooses hierarchical MSI-domain allocation when available, falls back to legacy architecture hooks otherwise, defines per-device MSI/MSI-X domain templates, and maps PCI requester IDs through OF or ACPI IORT firmware data.

## Important APIs/Data Structures

- `pci_msi_setup_msi_irqs()` and `pci_msi_teardown_msi_irqs()` are the allocation/free entry points used by the core MSI enable paths.
- `pci_msi_template` and `pci_msix_template` describe the irq chip callbacks, MSI descriptor operations, bus tokens, and supported flags for per-device domains.
- `pci_setup_msi_device_domain()` and `pci_setup_msix_device_domain()` create or switch per-device MSI domains.
- `pci_msi_domain_supports()` tests feature flags such as multi-MSI, MSI-X, no-mask, dynamic MSI-X, and contiguous-vector requirements.
- `pci_msi_domain_get_msi_rid()`, `pci_msi_map_rid_ctlr_node()`, and `pci_msi_get_device_domain()` translate PCI device IDs and DMA aliases to firmware MSI IDs and domains.

## Control Flow

MSI allocation first checks `dev_get_msi_domain()`. Hierarchical domains use `msi_domain_alloc_irqs_all_locked()` and `msi_domain_free_irqs_all_locked()`, while non-hierarchical or absent domains delegate to `pci_msi_legacy_setup_msi_irqs()` and `pci_msi_legacy_teardown_msi_irqs()`.

For per-device domains, `pci_setup_msi_device_domain()` refuses setup while MSI-X is enabled, reuses an existing MSI domain, removes an MSI-X domain if needed, and calls `pci_create_device_domain()`. The MSI-X variant mirrors this with the opposite enabled-state checks. Startup, shutdown, mask, and unmask callbacks update PCI MSI/MSI-X mask state and optionally invoke parent chip startup/shutdown or mask/unmask based on `msi_domain_info` flags.

RID helpers start from `pci_dev_id()`, walk DMA aliases with `pci_for_each_dma_alias()`, and then apply OF `msi-map` translation or ACPI IORT translation. Device-specific domain lookup tries OF first and IORT second.

## Dependencies

The file depends on generic IRQ domains, MSI core helpers, OF IRQ/MSI mapping, ACPI IORT MSI mapping, PCI DMA alias traversal, and internal MSI helpers from `msi.h`. It also depends on feature flags published by parent MSI domains through `struct msi_domain_info` or `msi_parent_ops`.

## Integration Points

The main callers are `msi.c` enable, restore, and free paths. Firmware integration is through OF `msi-map` / MSI controller phandles and ACPI IORT mappings. Architecture-specific legacy integration remains available behind `CONFIG_PCI_MSI_ARCH_FALLBACKS`.

## Risks

Incorrect domain switching can leave stale per-device MSI domains or descriptors attached to a device. Parent IRQ-chip conditional behavior is flag-sensitive, so a parent domain advertising the wrong startup or mask flags can leave interrupts enabled or disabled at the wrong time. RID alias selection is a compromise for DMA aliases and bridges, so unusual PCIe/PCI-X topologies can route MSIs through surprising requester IDs.

## Test/Build Signals

- Build coverage comes from `CONFIG_PCI_MSI`, `CONFIG_IRQ_DOMAIN`, `CONFIG_OF_IRQ`, and ACPI IORT combinations.
- MSI and MSI-X enablement should succeed both with hierarchical MSI domains and with legacy arch fallbacks where configured.
- Device logs and IRQ sysfs entries should show correct MSI/MSI-X allocation, masking, and teardown.
- Firmware-mapped systems should verify that translated RIDs reach the expected MSI controller.
