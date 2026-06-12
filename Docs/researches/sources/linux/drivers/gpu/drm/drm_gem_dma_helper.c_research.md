# Research: sources/linux/drivers/gpu/drm/drm_gem_dma_helper.c

## Purpose

This file implements GEM helpers for DRM devices that need buffers contiguous in device-visible DMA address space. It creates DMA-backed GEM objects, allocates coherent or write-combined DMA memory, supports dumb-buffer creation, maps buffers to userspace and kernel space, and handles PRIME import/export through scatter-gather tables.

## Important APIs/Data Structures

- `struct drm_gem_dma_object` extends a GEM object with `vaddr`, `dma_addr`, optional imported `sgt`, and `map_noncoherent`.
- `drm_gem_dma_default_funcs` provides default GEM object callbacks for free, debug info, sg-table export, vmap, mmap, and VM ops.
- `drm_gem_dma_create()` allocates a GEM DMA object and its backing DMA memory.
- `drm_gem_dma_free()` releases imported or native DMA backing, calls GEM object release, and frees the object.
- Dumb-buffer helpers are `drm_gem_dma_dumb_create_internal()` and `drm_gem_dma_dumb_create()`.
- Mapping and PRIME helpers include `drm_gem_dma_vmap()`, `drm_gem_dma_mmap()`, `drm_gem_dma_get_sg_table()`, `drm_gem_dma_prime_import_sg_table()`, and `drm_gem_dma_prime_import_sg_table_vmap()`.
- `drm_gem_dma_vm_ops` uses generic GEM VMA open/close reference handling.

## Control Flow

- Object creation starts in `__drm_gem_dma_create()`. It uses `driver->gem_create_object` if provided, otherwise allocates `struct drm_gem_dma_object`, installs default funcs, initializes either a private or shmem-backed GEM object, and creates a fake mmap offset.
- `drm_gem_dma_create()` rounds size to a page boundary, creates the object, then allocates DMA backing with either `dma_alloc_noncoherent()` or `dma_alloc_wc()` depending on `map_noncoherent`.
- Dumb-buffer creation computes pitch and size with either local minimum calculations or `drm_mode_size_dumb()`, then creates an object and publishes a GEM handle. The allocation reference is dropped after handle creation.
- Freeing distinguishes imported objects from native objects. Imported objects may have a dma-buf vmap to release and are destroyed through `drm_prime_gem_destroy()`. Native objects are freed through the matching DMA API.
- mmap adjusts `vm_pgoff` from the DRM fake offset back to buffer-relative zero, changes VMA flags from fault-based `VM_PFNMAP` setup to DMA mmap flags, and maps with `dma_mmap_pages()` or `dma_mmap_wc()`.
- PRIME import validates that the provided sg-table is contiguous enough for the dma-buf size, creates a private GEM object, records the DMA address from the first sg entry, and stores the sg-table.
- The vmap PRIME import variant maps the dma-buf first, imports the sg-table, and stores the returned virtual address for later use and cleanup.

## Dependencies

- DMA mapping APIs provide allocation, freeing, mmap, and sg-table conversion.
- DRM GEM core provides object initialization, mmap offsets, handle creation, VMA lifetime, and imported-object checks.
- DRM dumb-buffer helpers compute validated pitch and size for basic KMS buffers.
- PRIME and dma-buf APIs provide import/export, attachment, vmap, vunmap, and contiguous-size validation.

## Integration Points

- Drivers can use `drm_gem_dma_create()` in custom allocation paths or `drm_gem_dma_dumb_create()` as `drm_driver.dumb_create`.
- `drm_gem_dma_mmap()` is installed through GEM object funcs and is called by the GEM core mmap path.
- PRIME import callbacks can point to `drm_gem_dma_prime_import_sg_table()` or the vmap variant when a kernel virtual address is required.
- noMMU configurations can use `drm_gem_dma_get_unmapped_area()` as a file operation to return the direct DMA buffer virtual address.

## Risks

- The helper assumes imported buffers are contiguous in DMA address space; non-contiguous sg-tables are rejected.
- `map_noncoherent` changes both allocation and mmap behavior, so mismatched cache expectations can cause data visibility bugs.
- mmap failure calls `drm_gem_vm_close()` because `drm_gem_mmap_obj()` has already taken a mapping reference.
- PRIME import with vmap must unwind the dma-buf vmap if object import fails.
- DMA memory is allocated with `__GFP_NOWARN`; allocation failures may be quiet except for explicit DRM debug output.

## Test/Build Signals

- Build signal: drivers using `DRM_GEM_DMA_DRIVER_OPS`-style callbacks should link default free, mmap, vmap, sg-table, and dumb-create helpers.
- Dumb-buffer signal: create, map-offset, mmap, and close of dumb buffers should produce page-aligned sizes and valid DMA addresses.
- PRIME signal: importing a contiguous dma-buf should produce a GEM object with `dma_addr`; importing a non-contiguous sg-table should fail with `-EINVAL`.
- mmap signal: userspace mappings should succeed for write-combined and noncoherent variants and should release GEM VMA references on failure paths.
