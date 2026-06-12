# Research: sources/linux/drivers/gpu/drm/etnaviv/etnaviv_gem_prime.c

## Purpose
This file implements Etnaviv PRIME/dma-buf integration for GEM objects. It exports local GEM pages as SG tables, imports external dma-bufs as Etnaviv GEM objects, and provides PRIME pin, unpin, vmap, mmap, and release behavior.

## Important APIs/Data Structures
APIs are `etnaviv_gem_prime_get_sg_table`, `etnaviv_gem_prime_vmap`, `etnaviv_gem_prime_pin`, `etnaviv_gem_prime_unpin`, and `etnaviv_gem_prime_import_sg_table`. Internal pieces include `etnaviv_prime_lock_class` and `etnaviv_gem_prime_ops`, whose release/vmap/mmap callbacks handle imported buffers.

## Control Flow
Export SG-table creation requires pages to have already been pinned and converts them with `drm_prime_pages_to_sg`. PRIME vmap delegates to `etnaviv_gem_vmap` and wraps the address in an `iosys_map`. Pin/unpin get or put pages only for non-imported objects. Import creates a private WC GEM object sized to the dma-buf, assigns the imported SG table, allocates a page array, populates it from the SG table, adds the object to the GEM list, and returns the GEM base. Imported-object release unmaps any vmap through dma-buf, frees the page array, and calls `drm_prime_gem_destroy`.

## Dependencies
The file depends on DRM PRIME helpers, Linux dma-buf APIs, module namespace import for DMA_BUF, and Etnaviv GEM/driver helpers.

## Integration Points
`etnaviv_drm_driver.gem_prime_import_sg_table` points to the import function, and `drm_gem_object_funcs` in `etnaviv_gem.c` point to PRIME pin/unpin/get_sg_table/vmap. Imported objects use the PRIME ops table as their object-specific `etnaviv_gem_ops`.

## Risks
Export assumes pages are pinned before `get_sg_table`, warning and failing otherwise. Imported object page arrays mirror the SG table but ownership remains with the dma-buf exporter, so release must not unpin or free pages. The mmap callback drops the reference acquired by DRM mmap on success, which must stay aligned with core GEM mmap behavior.

## Test/Build Signals
Build signals include DMA_BUF namespace import and PRIME helper availability. Runtime signals include successful dma-buf import/export, valid SG page arrays, vmap/mmap of imported buffers, and clean release without freeing exporter-owned pages.
