# Research: sources/linux/drivers/iommu/exynos-iommu.c

## Purpose

This file implements the Samsung Exynos System MMU IOMMU driver. It manages SysMMU controller probing, version-specific register layouts, fault handling, runtime PM, owner/master relationships, a custom two-level page table format, IOMMU domain attach/detach, map/unmap, and TLB invalidation workarounds for several hardware generations.

## Important APIs/Data Structures

- `struct sysmmu_variant` abstracts register offsets and fault-info decoding for SysMMU v1/v3, v5, v7, and v7 VM-capable layouts.
- `struct sysmmu_drvdata` stores one controller's MMIO base, clocks, version, active state, master, current domain, list nodes, and `iommu_device`.
- `struct exynos_iommu_owner` is attached to each master device and lists all SysMMU controllers referenced by its device-tree `iommus` entries.
- `struct exynos_iommu_domain` stores the level-1 page table, per-section free level-2 counters, attached controllers, locks, and generic `iommu_domain`.
- Mapping helpers include `lv1set_section()`, `alloc_lv2entry()`, `lv2set_page()`, `exynos_iommu_map()`, `exynos_iommu_unmap()`, and `exynos_iommu_iova_to_phys()`.

## Control Flow

`exynos_iommu_init()` first checks whether matching DT nodes exist, creates an aligned kmem cache for level-2 tables, allocates a zero level-2 table used as the default fault entry, and registers the SysMMU platform driver. Each controller probe maps registers, requests its IRQ, obtains clocks, detects hardware version and register variant, initializes global page-entry encoding on first probe, sets a 36-bit DMA mask for v5+ hardware, selects a `dma_dev` for page-table cache maintenance, enables runtime PM, and registers an IOMMU device.

Client device-tree translation builds or extends `exynos_iommu_owner` with controller references. Device probing creates runtime PM links from the master to its controllers. Attaching a paging domain first detaches from identity/current state, records the domain page-table physical address in each controller, adds controllers to the domain client list, and enables controllers that are already runtime active. Mapping updates the custom level-1 or level-2 page tables under `pgtablelock`, synchronizes PTE cache lines through `dma_dev`, and performs FLPD/TLB invalidation workarounds where required. Unmap clears entries, updates counters, invalidates controller TLB entries, and returns the unmapped size.

## Dependencies

The driver depends on Linux platform, OF, IOMMU core, runtime PM, clocks, IRQ handling, DMA mapping/cache synchronization, slab/kmem cache allocation, generic IOMMU page allocation helpers, and `dma-iommu.h` for generic reserved-region reporting.

## Integration Points

- `exynos_iommu_ops` registers with the IOMMU core and supplies identity domain, release domain, paging domain allocation, device group, probe/release, OF xlate, reserved regions, attach, map, unmap, iova lookup, and free callbacks.
- Runtime PM links tie master device activity to SysMMU controller state.
- Fault handling calls `report_iommu_fault()` on the active domain and master; unhandled faults panic.
- `iommu_dma_get_resv_regions()` contributes generic reserved regions for DMA/MSI use.

## Risks

Global `PG_ENT_SHIFT`, `LV1_PROT`, `LV2_PROT`, and `dma_dev` are initialized from the first probed controller, assuming all controllers share compatible address encoding. The custom page-table code relies on `dma_map_single()` returning physical addresses for page tables and uses BUG/WARN paths when that invariant fails. SysMMU v3.x has documented faulty-entry caching bugs, so spacing/alignment requirements and FLPD cache invalidations are correctness-critical. Fault handling panics on unrecovered faults, which is appropriate for this hardware path but severe for bad mappings. Attach/detach modifies lists under several locks plus runtime PM mutexes, so ordering matters.

## Test/Build Signals

Build coverage requires Exynos IOMMU config, OF platform support, clocks, runtime PM, and IOMMU DMA helpers. Runtime signals include successful kmem cache and zero table allocation, controller version logs, correct optional clock acquisition, `iommu_device_register()` success, and DMA mask setup for v5+. Functional validation should cover multiple controllers per master, identity-to-paging attach and back, 1 MiB/64 KiB/4 KiB mappings, unmap TLB invalidation, suspend/resume restoring page-table base, and injected faults with client fault handlers.
