# Research: sources/linux/mm/memremap.c

## Purpose

`memremap.c` implements `memremap_pages()` and related `dev_pagemap` support for memory ranges that should have `struct page` metadata and participate in `ZONE_DEVICE`. It is the bridge between device-managed physical address ranges, memory hotplug section setup, dev_pagemap lookup, and device-page lifecycle callbacks for private, coherent, FS DAX, generic, and PCI P2PDMA memory.

## Important APIs/Data Structures

- Global mapping registry is `pgmap_array`, an xarray keyed by PFN and protected for lookup with RCU and `dev_pagemap` percpu references.
- Main APIs are `memremap_pages()`, `memunmap_pages()`, `devm_memremap_pages()`, `devm_memunmap_pages()`, `get_dev_pagemap()`, `free_zone_device_folio()`, `zone_device_page_init()`, `pgmap_pfn_valid()`, and `memremap_compat_align()`.
- Key structures are `struct dev_pagemap`, `struct range`, `struct mhp_params`, `struct vmem_altmap`, `struct percpu_ref`, `struct folio`, and `struct page`.
- Helper functions include `pfn_first()`, `pfn_end()`, `pfn_len()`, `pagemap_range()`, `pageunmap_range()`, and `pgmap_array_delete()`.

## Control Flow

`memremap_pages()` validates that at least one range is provided and that `vmemmap_shift` is supported. It checks type-specific requirements: device-private memory needs `CONFIG_DEVICE_PRIVATE`, `migrate_to_ram`, `folio_free`, and an owner; coherent memory needs `folio_free` and owner; FS DAX uses decrypted page protections; PCI P2PDMA uses noncached protections. It initializes completion and percpu references, then processes each range through `pagemap_range()`.

`pagemap_range()` rejects unsupported altmap/range combinations, checks for conflicts by probing `get_dev_pagemap()` at range endpoints, rejects ranges that intersect System RAM, stores the pgmap in `pgmap_array`, tracks PFN mappings, verifies `mhp_range_allowed()`, and enters memory-hotplug write mode. Private device memory calls `add_pages()` to create `struct page` metadata without a CPU linear mapping; CPU-accessible types add KASAN zero shadow and call `arch_add_memory()`. On success, it moves the PFN range to `ZONE_DEVICE`, exits hotplug locking, initializes device memmap metadata with `memmap_init_zone_device()`, and takes permanent per-page references for most public device-memory types.

`memunmap_pages()` kills the percpu reference, drops the permanent references for applicable types, waits for completion, unmaps each range with `pageunmap_range()`, exits the ref, and warns if altmap allocations were not released. `pageunmap_range()` removes the PFN range from the zone, removes pages or architecture memory depending on type, removes KASAN shadow for CPU-accessible mappings, untracks PFNs, and deletes the xarray entries after RCU synchronization.

`get_dev_pagemap()` loads the pgmap by PFN under RCU and only returns it if it can take a live percpu reference. `free_zone_device_folio()` releases device pages according to pgmap type: private/coherent pages call driver `folio_free()` and drop references, generic pages reset refcount for reuse, FS DAX pages wake waiters, and PCI P2PDMA calls driver free without dropping the same per-page ref pattern.

`zone_device_page_init()` prepares a returned/reused device page or compound page by clearing stale folio metadata, assigning the pgmap, verifying zone-device state, taking a pgmap reference, setting page count, locking the page, and preparing compound metadata when needed.

## Dependencies

- Memory hotplug APIs from `memory_hotplug.c`: `mem_hotplug_begin()`, `mem_hotplug_done()`, `mhp_range_allowed()`, `move_pfn_range_to_zone()`, `remove_pfn_range_from_zone()`, `add_pages()`, and `__remove_pages()`.
- Architecture memory mapping hooks: `arch_add_memory()`, `arch_remove_memory()`, KASAN zero shadow setup/removal, and page protection transforms.
- Resource validation uses `region_intersects()` against `IORESOURCE_SYSTEM_RAM`.
- Lifetime management relies on `percpu_ref`, completions, RCU, xarray, `devm_add_action_or_reset()`, and device-managed cleanup.
- Type-specific behavior depends on `CONFIG_ZONE_DEVICE`, `CONFIG_DEVICE_PRIVATE`, and pgmap operation callbacks.

## Integration Points

- Device drivers for HMM, DAX, persistent memory, CXL-like memory, generic device memory, and PCI peer-to-peer memory use `memremap_pages()` or `devm_memremap_pages()` to expose ranges with `struct page` backing.
- `pfn_to_online_page()` in memory hotplug consults `get_dev_pagemap()` for mixed sections with `ZONE_DEVICE` subsections.
- Fault/migration paths use pgmap callbacks such as `migrate_to_ram` and `folio_free` to move or free device-backed folios.
- Device-managed wrappers tie unmapping to device lifetime via devres action registration.

## Risks

- Xarray registration must be unwound exactly on failures; stale pgmap entries can make PFNs appear owned after memory has been removed.
- Reference lifetimes are type-dependent and subtle; killing the percpu ref before all pages are idle can block unmap, while missing `put_dev_pagemap()` leaks references.
- Private device memory intentionally lacks a CPU linear map, while other types require KASAN shadow and architecture memory mapping; using the wrong path can expose inaccessible memory or omit required mappings.
- Altmap support is restricted to the first range; multi-range altmap users are rejected.
- Ranges must not overlap System RAM or other pgmaps, and must fit the architecture hotplug range.

## Test/Build Signals

- Build signal: `memremap.o` is compiled when `CONFIG_ZONE_DEVICE` is enabled.
- Useful tests include mapping/unmapping each `MEMORY_DEVICE_*` type, conflict detection at range boundaries, System RAM overlap rejection, failure unwinding after xarray/pfnmap/KASAN/arch-add steps, devm cleanup, and pgmap lookup during teardown.
- Driver-oriented tests can validate that `folio_free`, `migrate_to_ram`, `wake_up_var()`, and generic page reuse paths are called for the correct pgmap type.
- `memremap_compat_align()` communicates namespace alignment constraints; tests that reconfigure pmem/DAX namespaces between raw mapping and page-backed modes should respect this value.
