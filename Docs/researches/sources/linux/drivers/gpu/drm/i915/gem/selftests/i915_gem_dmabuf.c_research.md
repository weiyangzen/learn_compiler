# Research: sources/linux/drivers/gpu/drm/i915/gem/selftests/i915_gem_dmabuf.c

## Purpose
This file tests i915 GEM dma-buf PRIME export/import behavior in both mock and live environments. It verifies self-import reuse, cross-device import behavior, LMEM restrictions, imported object access, ownership transfer, and exported vmap zero-initialization.

## Important APIs/Data Structures
Core subtests are `igt_dmabuf_export()`, `igt_dmabuf_import_self()`, `igt_dmabuf_import_same_driver_lmem()`, `igt_dmabuf_import_same_driver()`, `igt_dmabuf_import()`, `igt_dmabuf_import_ownership()`, and `igt_dmabuf_export_vmap()`. `verify_access()` uses a live context, a store-dword-capable engine, imported-object VMA pinning, `igt_gpu_fill_dw()`, and CPU mapping of the native object. The file toggles `force_different_devices` to force import paths.

## Control Flow
Mock selftests create a mock GEM device and run export, self-import, mock dma-buf import, ownership, and vmap cases. Live tests run export and same-driver import variants for LMEM-only, SMEM-only, and LMEM-plus-SMEM placements. Cross-device import creates a user object, exports it, imports it as a distinct GEM object, gets pages, verifies backing migration to system memory where required, writes through the imported object on GPU, and checks the original backing data.

## Dependencies
Dependencies include PRIME export/import APIs, dma-buf attachment/map/vmap helpers, mock dma-buf creation, mock DRM files, live context creation, GEM user object placement, memory-region metadata, and `igt_gem_utils`.

## Integration Points
The tests integrate with GEM object lifetime, dma-resv fences, dma-buf attach/map callbacks, i915 PRIME import/export, LMEM-to-SMEM migration policy, and GPU/CPU visibility of shared buffers.

## Risks
LMEM-only import is expected to fail with `-EOPNOTSUPP`; changes in peer-to-peer support or migration policy could alter this expectation. The same-driver import path deliberately forces different-device behavior. Fence waiting and GPU fill verification can expose synchronization bugs.

## Test/Build Signals
Build signals require dma-buf, PRIME, mock device, and GEM context helpers. Runtime pass signals include correct self-import object identity, expected LMEM-only failure code, successful distinct-object import for migratable placements, no data mismatch after GPU fill, and zeroed exported vmap contents.
