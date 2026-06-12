# Research: sources/linux/arch/powerpc/platforms/pseries/vio.c

## Purpose
Implements the pSeries Virtual I/O bus, including device discovery from OF, driver registration/matching, DMA/IOMMU setup, interrupt enable/disable wrappers, platform-facilities COP support, and optional CMO entitlement accounting for DMA-capable VIO devices.

## Important APIs/Data Structures
The file defines the synthetic parent `vio_bus_device`, exported bus type `vio_bus_type`, and core registration helpers `__vio_register_driver()`, `vio_unregister_driver()`, `vio_register_device_node()`, `vio_unregister_device()`, `vio_find_node()`, `vio_get_attribute()`, `vio_enable_interrupts()`, `vio_disable_interrupts()`, and `vio_h_cop_sync()`. Under `CONFIG_PPC_SMLPAR`, `struct vio_cmo`, `struct vio_cmo_pool`, and `struct vio_cmo_dev_entry` hold entitlement state, per-device tracking, balance work, and sysfs counters. DMA setup centers on `vio_build_iommu_table()` and optional custom `dma_map_ops`.

## Control Flow
Initialization is split across pSeries initcall stages: `vio_bus_init()` registers the bus and fake parent device, optional CMO sysfs, and bus-wide accounting state; `vio_device_init()` scans `/vdevice` and `/ibm,platform-facilities` and registers each child node as a `vio_dev`; `vio_init()` registers the bus with DMA debug. Device insertion builds a `vio_dev`, derives family/type/name/IRQ/resource-id from OF properties, installs IOMMU state when `ibm,my-dma-window` exists, and calls `device_register()`. Driver binding goes through `vio_bus_match()` and `vio_bus_probe()`, optionally running CMO probe/setup before the driver callback. Removal/shutdown paths tear down driver state, entitlement state, and IRQ mappings. `vio_h_cop_sync()` loops on HCALL busy/resource conditions until success, timeout, or terminal status.

## Dependencies
Depends on OF/device-core infrastructure, pSeries firmware feature tests, IOMMU and TCE helpers, DMA debug APIs, HCALL wrappers (`H_COP`, `h_vio_signal`), and optionally CMO/LPAR support. The file also consumes `struct vio_dev`/`struct vio_driver` definitions from `asm/vio.h`.

## Integration Points
This is the central bus glue for all pSeries VIO drivers. It integrates with generic driver core, OF enumeration, DMA/IOMMU subsystems, platform-facilities COP callers, and sysfs/uevent consumers through modalias and CMO attributes.

## Risks
CMO accounting is complex and shared across bus/device sysfs, delayed work, and DMA allocation paths; mistakes here can starve devices or misreport entitlement. Device-family inference depends on OF parent types and will skip unknown trees. `vio_h_cop_sync()` retry logic can spin until timeout on persistent resource pressure. IOMMU setup assumes the OF DMA window is well-formed.

## Test/Build Signals
Build is gated by pSeries VIO configuration and optional `CONFIG_PPC_SMLPAR`. Runtime signals include successful bus/device registration, populated `/sys/bus/vio`, correct modalias strings, functional DMA on devices with `ibm,my-dma-window`, and CMO sysfs counters when firmware advertises CMO. Common failure signals are missing OF properties, failed IOMMU table allocation, CMO allocation failures, and HCALL debug/error logs.
