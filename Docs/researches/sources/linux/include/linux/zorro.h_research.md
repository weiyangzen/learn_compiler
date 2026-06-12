# Research: sources/linux/include/linux/zorro.h

## Purpose
This header declares the Linux Zorro bus interface for Amiga AutoConfig devices. It defines Zorro device and driver objects, registration and discovery APIs, resource helpers, driver-data wrappers, and the bitmap describing unused Zorro II RAM.

## Important APIs/Data Structures
`struct zorro_dev` contains the expansion ROM description, `zorro_id`, embedded generic `struct device`, slot address and size, name buffer, and memory `struct resource`. `to_zorro_dev()` converts from generic device to Zorro device. `struct zorro_driver` contains a list node, driver name, optional ID table, `probe` and `remove` callbacks, and embedded `struct device_driver`; `to_zorro_driver()` converts back from the generic driver. `zorro_for_each_dev()` iterates over the global autoconfig device array. Public functions include `zorro_register_driver()`, `zorro_unregister_driver()`, and `zorro_find_device()`. `struct zorro_dev_init` carries temporary boot-time AutoConfig data. Resource and memory helpers include `zorro_resource_start()`, `zorro_resource_end()`, `zorro_resource_len()`, `zorro_resource_flags()`, `zorro_request_device()`, `zorro_release_device()`, `zorro_get_drvdata()`, and `zorro_set_drvdata()`.

## Control Flow
Early platform code records AutoConfig entries in `zorro_autocon_init`, then the Zorro core creates persistent `zorro_dev` objects in `zorro_autocon` and registers them with the device model. Drivers register a `zorro_driver` with an ID table and probe callback; the bus matches existing devices and calls `probe`, later calling `remove` on teardown if provided. Drivers can discover devices manually with `zorro_find_device()` or iterate the autoconfig array. When binding to device memory, drivers request the memory resource, store private data on the embedded generic device, and release the resource at removal.

## Dependencies
The header includes UAPI Zorro IDs, generic device model definitions, init annotations, resource management, module device table declarations, and architecture-specific `asm/zorro.h`. It depends on Amiga platform boot information, `ExpansionRom`, `zorro_id`, `ZORRO_NUM_AUTO`, global autoconfig arrays, and bitmap support for Zorro II RAM tracking.

## Integration Points
Zorro drivers integrate with the Linux driver model through embedded `struct device` and `struct device_driver`, with module autoloading through `struct zorro_device_id`. Platform memory management integrates through the `zorro_unused_z2ram` bitmap, where each bit represents a 64 KiB chunk in the 8 MiB Zorro II RAM range from `Z2RAM_START` to `Z2RAM_END`.

## Risks
`zorro_autocon_init` is marked `__initdata` and is only valid until init memory is freed. Drivers must not assume hot-plug behavior unless their `remove` path can handle it. Resource helpers wrap memory-region requests and require balanced release to avoid conflicts. The global autoconfig iteration macro assumes `zorro_autocon` and `zorro_num_autocon` are initialized. Zorro II RAM bitmap users must clear bits for allocated chunks consistently or risk overlapping allocations with other consumers.

## Test/Build Signals
Build signals include Amiga/m68k configurations with Zorro bus support and module device table generation for Zorro IDs. Runtime signals include enumeration of AutoConfig devices, driver probe/remove matching, resource request conflicts, driver-data round trips, `zorro_find_device()` traversal from a previous match, and correct accounting of `zorro_unused_z2ram` chunks.
