# Research: sources/linux/drivers/of/of_reserved_mem.c

## Purpose
`of_reserved_mem.c` parses `/reserved-memory`, reserves or allocates described regions with memblock, initializes region-specific reserved-memory drivers, and provides runtime APIs for devices to bind to `memory-region` entries.

## Important APIs/Data Structures
- Boot scanners: `fdt_scan_reserved_mem()` and `fdt_scan_reserved_mem_late()`.
- Reservation/allocation helpers: `early_init_dt_alloc_reserved_memory_arch()`, `early_init_dt_reserve_memory()`, `__reserved_mem_reserve_reg()`, `__reserved_mem_alloc_size()`.
- Driver-table hooks: `__reservedmem_of_table`, `reserved_mem_ops`, `fdt_fixup_reserved_mem_node()`, `fdt_validate_reserved_mem_node()`, `__reserved_mem_init_node()`.
- Runtime device APIs: `of_reserved_mem_device_init_by_idx()`, `of_reserved_mem_device_init_by_name()`, `of_reserved_mem_device_release()`, `of_reserved_mem_lookup()`, `of_reserved_mem_region_to_resource()`, `of_reserved_mem_region_to_resource_byname()`, `of_reserved_mem_region_count()`.
- State: static initial `reserved_mem_array`, dynamic `reserved_mem` pointer, `reserved_mem_count`, `total_reserved_mem_cnt`, and assigned-device list protected by `of_rmem_assigned_device_mutex`.

## Control Flow
Early scanning validates `/reserved-memory` root cell counts and `ranges`. It first reserves statically placed regions with `reg`; dynamic nodes with `size` are saved until after static reservations so allocations cannot overlap fixed regions. Dynamic allocations honor `alignment`, `alloc-ranges`, `no-map`, and driver validation callbacks. Once base and size are known, node fixup callbacks can mutate the flat node, and initialization callbacks populate `struct reserved_mem`.

`fdt_scan_reserved_mem_late()` runs again around unflattening to initialize remaining static regions and sort/check overlaps. Runtime device initialization parses a device's `memory-region` phandle, skips unavailable targets, looks up the corresponding reserved region by node basename, invokes region `device_init`, and records the assignment for later release. Resource helpers convert a memory-region entry to `struct resource`.

## Dependencies
The file depends on libfdt, early flat-tree helpers from `fdt.c`, memblock allocation/reservation/nomap APIs, kmemleak, sort, IO resources, OF platform/reserved-memory public APIs, and private constants from `of_private.h`.

## Integration Points
Reserved-memory providers register entries in the `__reservedmem_of_table` linker section. Device DMA setup in `device.c` uses these APIs for restricted DMA pools. Drivers use memory-region-to-resource and device-init helpers to acquire carveouts, shared DMA pools, or vendor-specific reserved regions.

## Risks
The ordering between static reservations and dynamic allocations is critical for avoiding overlap. `no-map` regions cannot overlap already reserved memory inside normal memory. The reserved-memory array starts with a fixed maximum and is later resized from memblock; allocation overflow and count mismatches are guarded but still produce boot errors. Lookup by `kbasename(np->full_name)` means duplicate node names under different paths can be ambiguous. Device assignments are list-tracked, so every successful init should be paired with release.

## Test/Build Signals
Boot logs report unsupported `/reserved-memory` formats, allocation failures, overlap detection, initialized nodes, and final region attributes. Build coverage depends on `CONFIG_OF_RESERVED_MEM` users and provider declarations. Runtime validation includes device probe success with `memory-region`, DMA restricted pool setup, and correct resource conversion.
