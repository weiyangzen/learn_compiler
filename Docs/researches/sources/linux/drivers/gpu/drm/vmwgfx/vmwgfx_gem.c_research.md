# Research: sources/linux/drivers/gpu/drm/vmwgfx/vmwgfx_gem.c

## Purpose

`vmwgfx_gem.c` connects vmwgfx TTM buffer objects to the DRM GEM and PRIME interfaces. It defines GEM object operations, creates user-visible GEM handles for vmwgfx BOs, imports external DMA-BUF scatter-gather tables, maps and mmaps native or imported objects, and exposes debugfs reporting for per-file GEM objects.

## Important APIs/data structures

- `vmw_gem_object_funcs` is the exported `struct drm_gem_object_funcs` table. It supplies free/open/close/print/pin/unpin/get_sg_table/vmap/vunmap/mmap/vm_ops callbacks.
- `vmw_vm_ops` wires GEM mmap faults and write faults to vmwgfx BO fault handlers and TTM VM open/close.
- `vmw_gem_object_create_with_handle()` creates a vmwgfx BO and a DRM GEM handle for a file.
- `vmw_prime_import_sg_table()` imports an external DMA-BUF attachment into a vmwgfx TTM SG BO.
- `vmw_gem_object_create_ioctl()` implements vmwgfx's alloc-dmabuf ioctl compatibility path.
- Debugfs helpers print BO placement, type, priority, pin count, and GEM refcount per open DRM file.

## Control flow

Native object creation starts with `vmw_gem_object_create_ioctl()`, which calls `vmw_gem_object_create_with_handle()`. That function chooses SYS placement when MOBs are available and VRAM otherwise, creates a device-type vmwgfx BO, then publishes it as a GEM handle. The ioctl fills the legacy reply fields, including mmap offset and current GMR fields, and drops the allocation reference because the handle owns the object.

PRIME import starts in `vmw_prime_import_sg_table()`. The imported DMA-BUF reservation object is locked, vmwgfx creates a `ttm_bo_type_sg` BO using the supplied sg table and shared reservation object, assigns `vmw_gem_object_funcs`, and returns the GEM object.

Mapping paths branch on whether the GEM object is imported. `vmw_gem_vmap()` uses `dma_buf_vmap()` for imports and rejects I/O-memory maps, while native objects use `ttm_bo_vmap()`. `vmw_gem_mmap()` clears the VMA's vmwgfx-private fields before delegating imported objects to `dma_buf_mmap()`; native objects use `drm_gem_ttm_mmap()`.

Debugfs initialization creates `vmwgfx_gem_info`. The show function locks the DRM file list, walks each file's object IDR under `table_lock`, converts GEM objects to vmwgfx BOs, and prints placement and refcount information.

## Dependencies

This file depends on `vmwgfx_bo.h` and `vmwgfx_drv.h` for BO conversion, creation, pinning, dirty/fault operations, placement domains, and device private state. It uses DRM GEM/PRIME/TTM helpers, DMA-BUF vmap/mmap operations, scatter-gather tables, Linux debugfs, RCU pid/task lookup, and TTM buffer-object internals.

## Integration points

- GEM handles created here are later consumed by execbuf, KMS framebuffer creation, PRIME import/export, and mmap/vmap paths.
- `vmw_gem_object_funcs` is attached to vmwgfx BO GEM bases and therefore controls core DRM object lifecycle.
- PRIME import integrates external DMA-BUF reservations with vmwgfx BO validation.
- Debugfs integrates with the primary DRM minor under `vmwgfx_gem_info`.

## Risks

Imported DMA-BUF objects use external mapping and reservation semantics; failing to clear VMA fields or rejecting unsupported I/O memory could route faults to the wrong backend. SG-table lifetime must match the imported BO. Pin/unpin callbacks assume the BO is already reserved by the DRM caller. The debugfs path walks live file/object state and must preserve locking order to avoid races with object close or process exit.

## Test/build signals

Build signals include successful compilation with DRM GEM TTM helper, PRIME, DMA-BUF, and optional debugfs enabled. Runtime signals include successful vmwgfx dmabuf allocation, mmap/vmap of native BOs, PRIME import of SG DMA-BUFs, handle creation/destruction, debugfs `vmwgfx_gem_info` output under active clients, and no warnings when imported DMA-BUF mmap drops the `drm_gem_mmap_obj()` reference.
