# Research: sources/linux/drivers/iommu/omap-iommu.c

## Purpose
`omap-iommu.c` implements the TI OMAP/DRA7 IOMMU driver. It bridges OMAP MMU registers, OMAP-format two-level page tables, runtime PM, fault IRQs, and the Linux generic IOMMU API. It supports one client device per paging domain, but that client can reference multiple OMAP IOMMU blocks, which are programmed in mirrored fashion.

## Important APIs/Data Structures
- `struct omap_iommu` is the hardware instance: MMIO base, syscon for DRA7 DSP MMU enable bits, current domain, page-directory pointer, DMA address, locks, saved register/TLB context, IRQ/debug state, and `struct iommu_device`.
- `struct omap_iommu_domain` tracks the generic `iommu_domain`, the attached device, domain lock, and a per-IOMMU array of `struct omap_iommu_device` entries containing per-instance page tables.
- `struct iotlb_entry`, `struct cr_regs`, and `struct iotlb_lock` are the internal TLB entry and lock/cam/ram abstractions used to load, preserve, save, restore, and flush OMAP TLB entries.
- IOMMU API entry points are collected in `omap_iommu_ops`: `domain_alloc_paging`, `probe_device`, `release_device`, `device_group`, `of_xlate`, identity-domain attach, and default domain ops for attach, map, unmap, free, and `iova_to_phys`.
- Exported compatibility APIs include `omap_iommu_save_ctx()`, `omap_iommu_restore_ctx()`, `omap_iommu_domain_activate()`, and `omap_iommu_domain_deactivate()`.

## Control Flow
Probe is DT-only. `omap_iommu_probe()` allocates the hardware object and saved-context storage, maps registers, reads DT properties such as `ti,#tlb-entries` and `ti,iommu-bus-err-back`, configures optional DRA7 DSP syscon data, installs `iommu_fault_handler()`, optionally adds sysfs, registers the IOMMU device, enables runtime PM, and adds debugfs.

Domain allocation creates an empty OMAP domain with page-size bitmap `SZ_4K | SZ_64K | SZ_1M | SZ_16M` and a forced 32-bit aperture. Device probing parses the consumer device's `iommus` phandles into a NULL-terminated `omap_iommu_arch_data` array stored in `dev_iommu_priv`.

Attach verifies the domain is unused, allocates one aligned 16 KiB L1 page directory per referenced IOMMU, then `omap_iommu_attach()` maps each table for DMA, sets `obj->iopgd`, runtime-resumes the hardware, and flushes all TLB entries. Detach clears all page-table entries, flushes TLBs, DMA-unmaps the L1 table, runtime-suspends the hardware, and clears domain links in reverse attach order.

Mapping converts the requested byte size to an OMAP CAM page-size encoding, initializes an `iotlb_entry`, and programs every IOMMU in the attached domain through `omap_iopgtable_store_entry()`. That path flushes any existing TLB entry, allocates or updates the L1/L2 page table entry based on 16 MiB, 1 MiB, 64 KiB, or 4 KiB size, flushes table cachelines for device visibility, and optionally prefetches the TLB entry. Unmap clears the corresponding entry in every mirrored IOMMU and returns zero if any instance failed to clear.

Runtime suspend disables the hardware and saves locked TLB entries; runtime resume re-enables platform hooks, restores locked TLBs, programs `MMU_TTB`, configures DRA7 syscon if needed, enables bus-error-back behavior if present, and turns on table walking.

## Dependencies
This file depends on `omap-iommu.h` for hardware structures and register definitions, `omap-iopgtable.h` for descriptor layout and address translation helpers, OMAP platform data hooks, DT/OF platform APIs, runtime PM, regmap/syscon, DMA mapping, IRQ APIs, and the generic Linux IOMMU core.

## Integration Points
The driver registers through `subsys_initcall(omap_iommu_init)` so it is available before OMAP ISP users. Consumer devices integrate through DT `iommus` properties and `dev_iommu_priv`. IOMMU core calls into `omap_iommu_ops`, while legacy OMAP consumers can still call exported save/restore and domain activate/deactivate functions. Debugfs hooks are compiled through `CONFIG_OMAP_IOMMU_DEBUG`.

## Risks
The domain model supports only one attached client device, so shared-domain use is intentionally rejected. The mirrored multi-IOMMU programming assumes all hardware instances remain in lockstep; partial map failure unwinds earlier instances, but unmap only reports a simplified failure state. The code relies on DMA and physical addresses matching for L2 page tables. Fault handling reports and clears hardware status but does not implement recovery beyond generic `report_iommu_fault()`. Some legacy platform hooks and DRA7-specific syscon behavior make power sequencing sensitive to platform data and DT correctness.

## Test/Build Signals
Build coverage is controlled by the surrounding OMAP IOMMU Kconfig/Makefile, with this file requiring OF, IOMMU API, DMA mapping, runtime PM, and platform-driver support. Useful runtime signals are probe logs showing hardware revision, `"<name> registered"`, IRQ fault logs with status and fault address, DMA mapping errors for L1/L2 tables, and runtime PM resume/suspend failures. Functional validation should cover 4 KiB, 64 KiB, 1 MiB, and 16 MiB map/unmap, multi-IOMMU mirrored attachment, identity detach, suspend/resume with locked TLBs, and DRA7 DSP syscon enable paths.
