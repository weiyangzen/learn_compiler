# Research: sources/linux/arch/powerpc/platforms/ps3/system-bus.c

## Purpose
This file implements the PS3 system bus abstraction. It registers a custom bus type, mediates opening and closing LV1-backed devices, manages MMIO region creation, supplies DMA mapping operations for SB and IOC0 devices, and exposes helper APIs for PS3 system-bus device and driver registration.

## Important APIs/data structures
Core types come from `platform.h`, especially `struct ps3_system_bus_device`, `struct ps3_system_bus_driver`, and `struct ps3_mmio_region`. `ps3_open_hv_device()` and `ps3_close_hv_device()` dispatch to bus- or GPU-specific LV1 open/close paths. `ps3_mmio_region_init()`, `ps3_mmio_region_create()`, and `ps3_free_mmio_region()` manage mapped MMIO windows. `ps3_system_bus_device_register()` and `ps3_system_bus_driver_register()` are the public registration APIs. The file also defines two `dma_map_ops` tables for SB and IOC0 devices.

## Control flow
`ps3_system_bus_init()` runs as a `core_initcall`, checks for PS3 LV1 firmware support, registers a fake root device, and registers the `ps3_system_bus` bus type. When a device is registered, the helper assigns its parent, bus, release hook, DMA ops, and generated name based on device type. Driver binding is handled through the bus match function on `match_id` and optional `match_sub_id`; probe/remove/shutdown then dispatch into the driver callbacks. DMA and MMIO helpers translate Linux memory operations into PS3-specific hypervisor mappings.

## Dependencies
The file depends on LV1 device, GPU, and MMIO services, generic device model support, generic DMA helpers, and PS3-local DMA region helpers such as `ps3_dma_map()` and `ps3_dma_unmap()`.

## Integration points
Every PS3 system-bus driver uses this layer for registration and DMA semantics. It is also coupled to repository-derived device metadata, IRQ setup elsewhere in the platform code, and exported modalias values for module autoloading.

## Risks
The `usage_hack` reference counting is explicitly marked as a hack and special-cases only selected devices, so open/close semantics are fragile. Several unsupported or unexpected device cases call `BUG()`. DMA support is incomplete: IOC0 scatter-gather mapping is unimplemented, and some paths are disabled or guarded by `CONFIG_PS3_DYNAMIC_DMA`. Error propagation often reduces detailed hypervisor failures to generic Linux errno values.

## Test/build signals
Runtime registration depends on `core_initcall(ps3_system_bus_init)` and `FW_FEATURE_PS3_LV1`. Expected signals are successful bus registration, named devices like `sb_XX` and `ioc0_XX`, valid `MODALIAS=ps3:<id>:<subid>` uevents, and functioning coherent/DMA mappings for bound PS3 drivers.
