# Research: sources/linux/drivers/gpu/drm/xe/xe_ttm_vram_mgr.c

## Purpose
`xe_ttm_vram_mgr.c` implements the Xe TTM resource manager for VRAM-like memory using the DRM GPU buddy allocator. It handles VRAM allocation/free, CPU-visible accounting, placement compatibility/intersection checks, debug output, SG table export, and shared initialization used by both VRAM and stolen memory.

## Important APIs/Data Structures
The manager operates on `struct xe_ttm_vram_mgr` and per-resource `struct xe_ttm_vram_mgr_resource`. Key callbacks are `xe_ttm_vram_mgr_new()`, `xe_ttm_vram_mgr_del()`, `xe_ttm_vram_mgr_intersects()`, `xe_ttm_vram_mgr_compatible()`, and `xe_ttm_vram_mgr_debug()`. Public APIs include `__xe_ttm_vram_mgr_init()`, `xe_ttm_vram_mgr_init()`, SG table allocation/free, and used/available/visible-size queries.

## Control Flow
Allocation bounds `lpfn`, rejects impossible sizes with `-E2BIG`, initializes the resource, checks manager usage, sets buddy allocation flags for top-down, contiguous, and range allocations, validates alignment, then locks the manager. It enforces visible-memory quota, allocates buddy blocks, computes visible bytes used, updates `visible_avail`, and sets `base.start` only when the resulting blocks are contiguous. Free reverses buddy allocation and visible accounting under the same lock. Init registers optional memory-cgroup region for real VRAM, initializes TTM and buddy state, sets the driver manager, marks it used, and installs a managed fini action.

## Dependencies
The file depends on DRM buddy allocation, TTM resource manager APIs, DMA mapping APIs for SG export, Xe BO/resource cursor helpers, device/VRAM region helpers, and DRM managed cleanup/cgroup registration.

## Integration Points
`xe_ttm_vram_mgr_init()` registers each `struct xe_vram_region` placement. `__xe_ttm_vram_mgr_init()` is also called by stolen memory setup. BO placement, eviction, DMA-buf/export paths, debugfs, and memory accounting query these manager callbacks and helper functions. SG export maps CPU-visible VRAM blocks as DMA resources for an external device.

## Risks
Visible-size accounting must stay synchronized with buddy allocations; leaks or double-free paths would corrupt availability. SG export refuses resources with non-visible bytes, returning `-EOPNOTSUPP`. Contiguous detection affects `base.start`, which some IO mapping paths still depend on. Allocation alignment smaller than buddy chunk size or unaligned BO size triggers warnings and errors.

## Test/Build Signals
Build validates TTM callback signatures and DRM buddy usage. Runtime signals include successful VRAM BO allocation across visible and non-visible ranges, correct visible accounting in debug output, SG export/import behavior, and clean manager teardown with `visible_avail == visible_size`.
