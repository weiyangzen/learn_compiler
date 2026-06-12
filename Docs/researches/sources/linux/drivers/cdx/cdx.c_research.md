# Research: sources/linux/drivers/cdx/cdx.c

## Purpose
This file is the CDX bus core. It defines the bus type, driver/device matching, controller registration, device creation/removal, sysfs/debugfs surfaces, DMA setup hooks, and global rescan/reset plumbing for CDX devices discovered by controller drivers.

## Important APIs/data structures
- `const struct bus_type cdx_bus_type`: central bus registration object with match/probe/remove/shutdown/DMA callbacks.
- `struct cdx_dev_params`: consumed by `cdx_device_add()` to instantiate discovered devices.
- `cdx_device_add()`, `cdx_bus_add()`, `cdx_register_controller()`, `cdx_unregister_controller()`: exported namespace APIs used by controller drivers.
- Sysfs attributes: `remove`, `reset`, `enable`, `modalias`, `driver_override`, plus vendor/device/class fields.
- Resource exposure helpers: `cdx_create_res_attr()` and `cdx_mmap_resource()` create per-resource sysfs binary files.
- `cdx_dev_reset()`, `cdx_set_master()`, `cdx_clear_master()`: runtime configuration helpers delegated to controller operations.

## Control flow
- `postcore_initcall(cdx_bus_init)` registers the `cdx` bus and a debugfs root.
- Controller drivers call `cdx_register_controller()`, which allocates a controller ID, serializes on `cdx_controller_lock`, and invokes the controller’s `scan()` callback.
- Scan paths typically call `cdx_bus_add()` to publish bus nodes and `cdx_device_add()` for each discovered endpoint.
- Device binding uses `cdx_bus_match()`, which checks vendor/device/class IDs and enforces `driver_override` or `override_only` rules.
- `cdx_probe()` optionally sets up generic MSI device data and then invokes the bound `struct cdx_driver` probe callback.
- User-triggered sysfs writes can remove devices, reset devices or child devices, or enable/disable a bus through controller ops.
- Bus-level `rescan` first unregisters all current devices and then walks DT nodes with compatible `xlnx,versal-net-cdx`, re-invoking controller scans.

## Dependencies
- Public CDX type definitions from `<linux/cdx/cdx_bus.h>`.
- Device tree DMA and platform support (`of_dma_configure_id`, `for_each_compatible_node_scoped`, `platform_get_drvdata`).
- IOMMU/default-domain support and generic MSI setup.
- Debugfs and sysfs infrastructure.

## Integration points
- Consumer CDX function drivers register against `cdx_bus_type` through `__cdx_driver_register()`.
- Controller implementations in `drivers/cdx/controller` use the exported add/register helpers.
- Resource binary attributes let userspace mmap CDX MMIO windows directly.
- The bus-level rescan path is tied to the DT compatible string rather than a controller registry list.

## Risks
- The global rescan strategy removes every CDX device on the bus type, then re-walks DT nodes by compatible string; that is broad and could surprise multi-controller setups.
- Resource attributes are created with `GFP_ATOMIC` despite being used during device creation, which is conservative but may complicate allocation behavior.
- `driver_override_show()` emits `%s` from `cdx_dev->driver_override`; if the pointer were unexpectedly NULL, behavior would depend on the kernel’s `sysfs_emit` formatting expectations.
- Controller callbacks are trusted heavily for enable/disable/reset semantics, so bad firmware adapters can destabilize bus state.

## Test/build signals
- Built when `CONFIG_CDX_BUS` is enabled.
- Exported symbols are namespaced for controller consumers (`CDX_BUS_CONTROLLER`) and global for driver consumers.
- Healthy runtime signals include successful `cdx` bus registration, visible sysfs/debugfs entries, successful `device_add()`, and binding of CDX client drivers.
- There are no in-file tests; practical validation is controller probe, scan, bind, sysfs actions, and DMA/IOMMU configuration success.
