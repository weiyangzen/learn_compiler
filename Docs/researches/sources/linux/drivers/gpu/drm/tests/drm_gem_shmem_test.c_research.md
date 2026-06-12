# Research: sources/linux/drivers/gpu/drm/tests/drm_gem_shmem_test.c

## Purpose

This file is a KUnit suite for GEM shmem-backed object helpers. It tests object creation, importing private shmem GEM objects from scatter/gather tables, page pinning, virtual mapping, PRIME scatter/gather table export, driver scatter/gather table caching, madvise state transitions, and purge behavior.

## Important APIs and Data Structures

- `TEST_SIZE` is a 1 MiB test object size and `TEST_BYTE` is the byte pattern used for vmap read/write checks.
- KUnit action wrappers cover `kfree()`, `sg_free_table()`, `drm_gem_shmem_free()`, and `drm_gem_shmem_unpin()` cleanup.
- The fixture stores a `struct drm_device *` in `test->priv`, allocated with `DRIVER_GEM`.
- Tested APIs include `drm_gem_shmem_create()`, `drm_gem_shmem_free()`, `drm_gem_shmem_prime_import_sg_table()`, `to_drm_gem_shmem_obj()`, `drm_gem_shmem_pin()`, `drm_gem_shmem_unpin()`, `drm_gem_shmem_vmap()`, `drm_gem_shmem_vunmap()`, `drm_gem_shmem_get_sg_table()`, `drm_gem_shmem_get_pages_sgt()`, `drm_gem_shmem_madvise()`, `drm_gem_shmem_is_purgeable()`, and `drm_gem_shmem_purge()`.
- Linux DMA-BUF, DMA mapping, scatterlist, and `iosys_map` helpers are used to model PRIME import/export and CPU mappings.

## Control Flow

The init function allocates a KUnit parent device and DRM device with GEM support. Object creation checks size, shmem file presence, and GEM function pointers. Private import builds a mock buffer and one-entry scatter/gather table, maps it for DMA, imports it through the PRIME path, verifies no shmem file is attached, confirms the imported `sgt`, and lets GEM shmem free own the table. Pinning creates pages, checks the page refcount, validates each backing page, then unpins and checks cleanup.

The vmap test maps the object into an `iosys_map`, writes `TEST_BYTE` across the whole object, reads every byte back, and unmaps. Scatter/gather export tests check that exported tables cover at least `TEST_SIZE` and whether the object caches the table. Madvise tests move from default `0` to positive `1`, then negative `-1`, and verify negative state is terminal. Purge tests make the object purgeable via madvise and `get_pages_sgt()`, purge it, and check pages, `sgt`, and madv state are cleared/updated.

## Dependencies

The file includes Linux DMA-BUF, iosys-map, sizes, KUnit, DRM device, driver, GEM, GEM shmem helper, and DRM KUnit helper headers. It imports the `EXPORTED_FOR_KUNIT_TESTING` namespace. DMA mask setup and `dma_map_sgtable()` are required in the private import test to avoid warnings during free on debug kernels.

## Integration Points

GEM shmem helpers are used by DRM drivers that back GEM objects with shmem pages and need PRIME sharing, CPU mapping, page pinning, and purgeable memory management. These tests exercise the memory lifecycle from creation through mapping/export/purge and validate cleanup ownership between KUnit actions and GEM shmem free paths.

## Risks

The suite touches real memory allocation, page pinning, DMA mapping, and full-object byte verification over 1 MiB, so runtime environment and debug kernel behavior can matter. The private import test carefully transfers ownership of the scatter/gather table to `drm_gem_shmem_free()`; incorrect cleanup action ordering could double-free. The tests cover success paths and selected state transitions but not concurrent mapping/pinning or failure-injection paths.

## Test and Build Signals

The suite is named `drm_gem_shmem` and is registered with `kunit_test_suite()`. Build signals include successful compile with GEM shmem helpers and exported KUnit-testing namespace access. Runtime signals include correct GEM object fields, page/vmap refcounts, non-NULL pages and scatterlist entries, total scatterlist length at least `TEST_SIZE`, byte-accurate vmap reads, madvise return values, purgeability state, and cleared pages/sgt after purge.
