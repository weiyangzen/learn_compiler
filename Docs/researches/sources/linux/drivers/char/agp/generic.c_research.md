# Research: sources/linux/drivers/char/agp/generic.c

## Purpose
`generic.c` is the shared AGPGART backend. It owns generic `agp_memory` lifecycle management, bridge capability reporting, AGP mode negotiation, generic GATT allocation/programming, and default page allocation helpers that chipset-specific bridge drivers reuse.

## Important APIs and Data Structures
- `struct agp_memory` objects are created by `agp_create_memory()` or `agp_create_user_memory()` and freed by `agp_free_memory()`.
- `agp_allocate_memory()`, `agp_bind_memory()`, and `agp_unbind_memory()` are the main exported APIs for allocating pages and inserting/removing them from a bridge aperture.
- `agp_copy_info()` populates `struct agp_kern_info` from `struct agp_bridge_data`.
- Generic GATT helpers are `agp_generic_create_gatt_table()`, `agp_generic_free_gatt_table()`, `agp_generic_insert_memory()`, and `agp_generic_remove_memory()`.
- Generic page helpers are `agp_generic_alloc_pages()`, `agp_generic_alloc_page()`, `agp_generic_destroy_pages()`, and `agp_generic_destroy_page()`.
- Global state includes `agp_gatt_table`, `agp_memory_reserved`, and the implicit global `agp_bridge`.

## Control Flow
- Allocation starts in `agp_allocate_memory()`, which checks the bridge memory limit, dispatches special/user types to bridge callbacks, and otherwise allocates backing pages via bridge page allocators or the generic page loop.
- Binding starts in `agp_bind_memory()`: it validates state, flushes caches once per allocation, calls the bridge driver's `insert_memory()`, then marks the object bound and links it into `bridge->mapped_list`.
- Unbinding mirrors that path through `agp_unbind_memory()`, bridge `remove_memory()`, and mapped-list removal.
- AGP enablement runs through `agp_generic_enable()`, which reads bridge status, calls `agp_collect_device_status()` to intersect bridge/card/requested capabilities, optionally enables AGP 3.5 isoch support, and then programs all AGP devices with `agp_device_command()`.
- GATT setup in `agp_generic_create_gatt_table()` derives aperture parameters from the driver's size table, allocates page-backed GATT memory, maps it UC/I/O, stores bus addresses into `agp_bridge`, and fills entries with the scratch page.
- AGP 3-specific helpers (`agp3_generic_fetch_size()`, `agp3_generic_configure()`, `agp3_generic_tlbflush()`, `agp3_generic_cleanup()`) provide a separate register programming path for bridges using AGP 3 register layout.

## Dependencies
- Uses core kernel memory management, PCI config-space access, DMA/page helpers, CPU cache attribute helpers, and SMP cache flush helpers.
- Includes `agp.h` and relies heavily on `struct agp_bridge_driver` callback tables supplied by chipset drivers.
- Uses architecture-specific behavior: x86 memory attribute toggling, non-x86 AGP page mapping, and CPU-wide IPI cache flushes.

## Integration Points
- This file is the common substrate for most bridge drivers in the same directory, including Intel, SiS, VIA, NVIDIA, ServerWorks, and UniNorth variants.
- `agp_collect_device_status()` and `agp_device_command()` integrate with discovered VGA/AGP devices outside the host bridge itself.
- Exported symbols are intended for other AGP bridge implementations and for drivers that still consume the AGP core interface.

## Risks
- The code depends on the global `agp_bridge`, so bridge-local correctness and concurrency are only partially encapsulated.
- Several comments note address width limitations, especially the generic GATT path's handling of physical addresses above 4 GiB.
- Mode negotiation tolerates many broken BIOS/device reports by force-correcting capability bits; that is pragmatic but makes behavior dependent on legacy errata paths.
- GATT memory attribute changes and cache flush ordering are architecture-sensitive and easy to regress.

## Test/Build Signals
- Many functions are `EXPORT_SYMBOL` or `EXPORT_SYMBOL_GPL`, which signals this file is treated as AGP core API, not a private helper.
- There is no self-test code here; validation is indirect through successful bridge probing, aperture programming, bind/unbind behavior, and suspend/resume paths in chipset drivers.
- Build-time behavior changes under `CONFIG_X86`, and AGP 3 code paths depend on bridge-reported version/capability data.
