# Research: sources/linux/drivers/gpu/drm/xe/display/xe_display_bo.c

## Purpose
This file provides the Xe implementation of the Intel display BO interface: protected-content checks, framebuffer BO validation, cache-coherency setup, lookup, and cleanup.

## Important APIs/data structures
- `xe_display_bo_is_protected()` delegates protected BO detection to Xe BO state.
- `xe_display_bo_read_from_page()` reads BO contents for display helpers.
- `xe_display_bo_framebuffer_init()` validates 64K physical alignment requirements and forces WC display coherency when possible.
- `xe_display_bo_framebuffer_fini()` releases the BO reference and unpins kernel framebuffers if needed.
- `xe_display_bo_framebuffer_lookup()` resolves GEM handles and enforces dGPU VRAM or imported dma-buf eligibility.
- `xe_display_bo_interface` publishes these callbacks plus PXP key checking and PRIME mmap.

## Control flow
Framebuffer init takes a BO reference, reserves the BO, verifies special 64K requirements, rejects VM-bound BOs if WC must be changed, sets `XE_BO_FLAG_FORCE_WC`, and unreserves the BO. Lookup rejects missing handles and, on dGPU, BOs that cannot migrate to VRAM unless they are imported scatter-gather objects. Fini reverses the framebuffer reference and unpins pinned kernel BOs.

## Dependencies
The file depends on DRM GEM helpers, the Intel display parent interface, Intel framebuffer modifier helpers, Xe BO APIs, and Xe PXP key checking.

## Integration points
`xe_display.c` registers `xe_display_bo_interface` with the shared display layer. Framebuffer creation, PRIME mmap, protected content handling, and plane scanout validation call through this interface.

## Risks
Changing caching mode after VM_BIND is rejected because it can break coherency assumptions. The dGPU lookup rule prevents non-migratable BOs from becoming scanout buffers. Fini unpins pinned kernel framebuffers, so pin ownership must stay consistent with callers.

## Test/build signals
Build signals are successful linkage of `xe_display_bo_interface`. Runtime signals include `ADDFB` rejecting bad 64K or non-migratable BOs, successful scanout from valid BOs, protected content key checks, and clean BO refcounting after framebuffer destruction.
