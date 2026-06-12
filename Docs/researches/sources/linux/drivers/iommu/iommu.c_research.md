# Research: sources/linux/drivers/iommu/iommu.c

## Purpose
This is the central Linux IOMMU core implementation. It registers IOMMU providers, probes devices on supported buses, creates and manages IOMMU groups, allocates and switches domains, exposes group sysfs attributes, performs map/unmap operations, manages DMA ownership, supports PASID and attach handles for IOMMUFD, handles reserved regions, and coordinates reset-time IOMMU blocking for PCI devices.

## Important APIs and Data Structures
- `struct iommu_group`: group kobject, device list, PASID xarray, default/blocking/current domains, ownership counters, reset recovery state, and driver private data.
- `struct group_device`: per-device group membership record, including reset block state.
- `iommu_device_register()` / `iommu_device_unregister()`: register provider instances and probe or release devices on known buses.
- Group APIs: `iommu_group_alloc()`, `iommu_group_add_device()`, `iommu_group_remove_device()`, `iommu_group_get()`, `iommu_group_put()`, `iommu_group_for_each_dev()`, `iommu_group_id()`.
- Domain APIs: `iommu_paging_domain_alloc_flags()`, `iommu_domain_free()`, `iommu_attach_device()`, `iommu_attach_group()`, `iommu_detach_device()`, `iommu_detach_group()`.
- Mapping APIs: `iommu_map()`, `iommu_map_nosync()`, `iommu_unmap()`, `iommu_unmap_fast()`, `iommu_map_sg()`, `iommu_iova_to_phys()`.
- Ownership/PASID APIs: `iommu_device_claim_dma_owner()`, `iommu_device_release_dma_owner()`, `iommu_attach_device_pasid()`, `iommu_replace_device_pasid()`, `iommu_detach_device_pasid()`, `iommu_attach_group_handle()`, `iommu_replace_group_handle()`, `iommu_attach_handle_get()`.

## Control Flow
Initialization is split between `subsys_initcall(iommu_subsys_init)`, which chooses default domain policy and registers bus notifiers, and `core_initcall(iommu_init)`, which creates the `iommu_groups` kset and debugfs. Provider registration adds an `iommu_device` to the global list and probes each supported bus. Device probing creates `dev->iommu`, resolves firmware ops, calls driver `probe_device()`, links sysfs entries, assigns an IOMMU group, creates default domains, and installs DMA ops.

Domain switching runs under `group->mutex`. The core validates ownership, group compatibility, direct-mapping requirements, recovery state, and driver callbacks, then iterates all devices in the group and calls `attach_dev()`. Mapping paths validate paging domains and page-size alignment, choose the largest supported mapping granularity, call generic page-table or generic-pt backends, trace the result, and unwind partial maps on failure. PASID paths maintain `group->pasid_array`, stage xarray entries only after attach succeeds, and use blocked domains for detach.

## Dependencies
This file depends on the Linux device model, supported bus types, PCI/ATS/PASID helpers, MSI helpers, firmware node parsing, DMA-IOMMU helpers, generic page-table IOMMU support, trace events, IDA, xarray, kobject sysfs, and the local `iommu-priv.h`. IOMMU drivers provide `struct iommu_ops` and `struct iommu_domain_ops` callbacks used throughout.

## Integration Points
It integrates with `iommu-sysfs.c` for IOMMU-device links, `iommu-traces.c` for tracepoints, DMA API setup through `dma-iommu.h`, PCI reset flows, MSI mapping through `iommu_dma_prepare_msi()`, and IOMMUFD via `IOMMU_COOKIE_IOMMUFD`, attach handles, PASID replacement exports, and software MSI dispatch. Sysfs group files expose group type, name, and reserved regions to userspace.

## Risks
Locking and lifetime rules are the main risk: group membership, domain attach, PASID updates, and reset blocking all depend on `group->mutex`, while `iommu_attach_handle_get()` has lockless lifetime expectations. Attach failure paths must restore prior domains to avoid use-after-free or inconsistent hardware state. Reserved direct mappings can prevent blocking-domain use. PASID and reset recovery paths must not expose a partially attached domain to PRI or ATS users.

## Test and Build Signals
Build signals include successful compilation with enabled bus/IOMMU configs and no missing exported symbols for IOMMUFD internals. Runtime signals include correct `/sys/kernel/iommu_groups` population, expected `type` sysfs behavior, trace events for group add/remove and map/unmap, DMA API operation after probe, IOMMUFD attach-handle behavior, PASID attach/replace/detach success, and PCI reset prepare/done paths restoring domains.
