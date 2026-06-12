# Research: sources/linux/drivers/iommu/amd/iommu.c

## Purpose

This is the main AMD-Vi IOMMU runtime driver. It binds Linux IOMMU core operations to AMD device table entries, protection domains, generic page-table backends, PCI ATS/PASID/PRI capability setup, IOTLB invalidation, page-request completion, default domain policy, reserved regions, and x86 IRQ remapping support. It is also the hub that wires optional AMD iommufd hooks into `amd_iommu_ops`.

## Important APIs/Data Structures

- `const struct iommu_ops amd_iommu_ops` exposes capability checks, hardware info, blocked/identity/release domains, paging/SVA domain allocation, probe/release, grouping, reserved regions, attach deferral, default-domain choice, page-response handling, and vIOMMU sizing/init hooks.
- `struct protection_domain` represents an AMD translation domain and owns the page-table object, domain ID, attached devices, attached IOMMUs, optional vIOMMUs, dirty-tracking state, and locking.
- `struct iommu_dev_data` is per-device AMD state, including device ID, domain pointer, DTE lock, PCI capability flags, ATS/PASID/PRI state, GCR3 table information, PPR/IOPF state, interrupt-remapping limits, and deferred attach state.
- `struct dev_table_entry` updates are funneled through `update_dte256()` and `amd_iommu_update_dte()` to preserve required ordering of valid/guest-valid bits across 256-bit DTE updates.
- `amd_iommu_domain_alloc_paging_flags()` selects AMDv1, AMDv2, dirty-tracking, PASID, or nest-parent compatible domains according to requested `IOMMU_HWPT_ALLOC_*` flags and hardware capabilities.
- IRQ remapping structures and callbacks include `amd_ir_chip`, `amd_ir_domain_ops`, `irte_32_ops`, `irte_128_ops`, and guest-APIC exported helpers such as `amd_iommu_update_ga()`.

## Control Flow

Device probing starts in `amd_iommu_probe_device()`: it validates the device, finds the responsible IOMMU, initializes or reuses `iommu_dev_data`, clones PCI aliases into the device table, configures MSI domain routing, computes PASID/interrupt limits, and prepares ATS for PCI devices. Attach flows enter `amd_iommu_attach_device()`, detach any old domain, enforce dirty-tracking hardware constraints, and call `attach_device()` to reference the domain/IOMMU pair, initialize GCR3 tables for SVA-capable domains, enable PCI ATS/PASID/PRI as needed, link the device into the domain list, and program its DTE.

DTE programming builds a clear, v1, v2/GCR3, or passthrough entry using `set_dte_entry()` and then calls `amd_iommu_update_dte()`. That path writes upper/lower 128-bit halves in an order chosen from old/new valid and guest-valid state, clones aliases, invalidates device table caches, and waits for command completion.

Page-table invalidation is routed through domain operations: mapping sync calls `amd_iommu_iotlb_sync_map()` only when non-present caching requires it, unmap sync calls `amd_iommu_iotlb_sync()`, and full flushes call `amd_iommu_flush_iotlb_all()`. Internally, `amd_iommu_domain_flush_pages()` chooses v1 domain-ID invalidation, v2 per-device GCR3 domain invalidation, optional nested hDomID invalidation through vIOMMU state, and ATS IOTLB invalidation.

The optional IRQ remapping block builds or allocates interrupt-remapping tables, writes 32-bit or 128-bit IRTE formats, creates an MSI parent IRQ domain, and supports guest posted interrupts by toggling guest-mode IRTE state and updating run/destination fields.

## Dependencies

The file depends on Linux PCI, ACPI, DMA mapping, IRQ/MSI, notifier, x86 APIC/IO-APIC/irq-remapping, AMD IOMMU public headers, generic page-table IOMMU support, local AMD headers, optional `CONFIG_IRQ_REMAP`, optional SNP/memory encryption state, and optional iommufd hooks from `iommufd.h`.

## Integration Points

This file integrates with the IOMMU core through `amd_iommu_ops` and domain ops, with the generic page-table library through `pt_iommu_amdv1_init()` and `pt_iommu_x86_64_init()`, with AMD nested/iommufd support through vIOMMU and hDomID flush lists, with SVA/PASID support through GCR3 table helpers used by `pasid.c`, with PPR/IOPF through `amd_iommu_complete_ppr()` and page-response callbacks, and with x86 IRQ infrastructure through `amd_iommu_create_irq_domain()` and exported guest interrupt helpers.

## Risks

DTE update ordering is high risk because hardware reads the whole 256-bit entry while software writes two 128-bit halves; incorrect ordering can expose mixed host/guest translation state. Domain flush logic must cover v1, v2, ATS, non-present cache, and nested hDomID aliases, so missing one path can leave stale translations. PCI capability enablement is conditional and partly best-effort; PRI failure intentionally leaves devices usable but disables PRI. Default identity mapping is suppressed for untrusted devices, memory encryption, and SNP, and changing that logic affects isolation. IRQ remapping has separate 32-bit and GA 128-bit formats, with special non-cached guest fields that must be updated consistently.

## Test/Build Signals

Build coverage depends on the AMD IOMMU driver configuration plus `CONFIG_IRQ_REMAP` for the IRQ-remapping section and `CONFIG_AMD_IOMMU_IOMMUFD` for non-null iommufd hooks. Runtime signals include AMD-Vi probe messages, device attach failures, DTE/PPR/event log diagnostics, IOTLB completion timeouts, default-domain behavior for PASID-capable devices, and interrupt-remapping allocation failures. Useful validation paths are booting with AMD IOMMU enabled, PCI DMA with ATS devices, VFIO/iommufd domain allocation with dirty-tracking/PASID/nesting flags, SVA page-request traffic, and x86 interrupt-remapping exercise.
