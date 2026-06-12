# Research: sources/linux/drivers/iommu/iommu-priv.h

## Purpose
Collects private declarations and inline helpers shared inside the generic IOMMU subsystem, including device ops lookup, fwspec helpers, attach-handle APIs, iommufd MSI helper declarations, PASID replacement, and debug-pagealloc wrappers.

## Important APIs/Data Structures
Defines `dev_iommu_ops()`, `iommu_fwspec_ops()`, debug wrappers `iommu_debug_map()`, `iommu_debug_unmap_begin()`, `iommu_debug_unmap_end()`, and `iommu_debug_init()`. Declares internal functions such as `dev_iommu_free()`, `iommu_ops_from_fwnode()`, `iommu_device_register_bus()`, `iommu_attach_handle_get()`, `iommu_replace_group_handle()`, and `iommu_replace_device_pasid()`.

## Control Flow
Most logic is inline dispatch. `dev_iommu_ops()` trusts that successful probe installed valid ops. Debug wrappers call the heavy implementation only when `CONFIG_IOMMU_DEBUG_PAGEALLOC` and `iommu_debug_initialized` static key are active; otherwise they compile to no-ops.

## Dependencies
Depends on public `linux/iommu.h`, debug pagealloc public header, MSI types, and optional `CONFIG_IOMMUFD_DRIVER_CORE` plus `CONFIG_IRQ_MSI_IOMMU`.

## Integration Points
Used by `io-pgfault.c`, `iommu-sva.c`, debug-pagealloc code, and generic IOMMU internals that need private attach and device-management APIs unavailable to external drivers.

## Risks
This is an internal contract header: stale prototypes can break multiple subsystem files. `dev_iommu_ops()` assumes `dev->iommu` and `iommu_dev` are valid, so callers must use it only after IOMMU probe/setup. Stubbed `iommufd_sw_msi()` returns `-EOPNOTSUPP` when support is absent.

## Test/Build Signals
Build signals come from all generic IOMMU configurations, especially with/without debug pagealloc and iommufd MSI support. Runtime signals are successful attach-handle lookup/replacement and no-op versus active debug wrappers as configured.
