# Research: sources/linux/drivers/gpu/drm/qxl/qxl_prime.c

## Purpose
This file provides the GEM PRIME hooks for QXL objects while intentionally declining external dma-buf sharing operations that do not make sense for this virtual device.

## Important APIs/data structures
- `qxl_gem_prime_pin()` and `qxl_gem_prime_unpin()` pin or unpin the underlying QXL BO.
- `qxl_gem_prime_get_sg_table()` and `qxl_gem_prime_import_sg_table()` return `-ENOSYS`.
- `qxl_gem_prime_vmap()` and `qxl_gem_prime_vunmap()` delegate to QXL BO vmap helpers.

## Control flow
Pin, unpin, map, and unmap convert the `drm_gem_object` to `struct qxl_bo` and call the corresponding BO helper. SG table export and import fail immediately.

## Dependencies
The file depends on QXL GEM-to-BO conversion, BO pinning, BO vmap helpers, DRM PRIME object callbacks, and `iosys_map`.

## Integration points
`qxl_object.c` installs these functions in `qxl_object_funcs`. `qxl_drv.c` also exposes PRIME driver helpers for GEM mmap and PRIME handle operations through DRM core facilities.

## Risks
The comment states there should not be another driver sharing buffers with QXL, so dma-buf import/export is unsupported. Callers expecting generic PRIME sharing will receive `-ENOSYS`. Pin/unpin helpers assume the BO reservation state expected by the locked BO helpers.

## Test/build signals
PRIME mmap/vmap operations should work for local QXL objects. SG-table export/import tests should fail predictably with `-ENOSYS` rather than partial behavior.
