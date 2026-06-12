# Research: sources/linux/drivers/gpu/drm/i915/i915_gem.c

## Purpose
This file implements broad GEM core behavior for i915: aperture reporting, object unbinding, legacy pread/pwrite paths, GGTT-assisted CPU access, software-finish and madvise ioctls, GGTT pinning helpers, runtime suspend cleanup, GEM initialization/teardown, workqueue draining, and per-file GEM open setup.

## Important APIs/Data Structures
- `i915_gem_get_aperture_ioctl()` reports total and available GGTT aperture.
- `i915_gem_object_unbind()` unbinds all bound VMAs for an object with flags controlling active waits, async unbind, test-only behavior, VM trylock, and RCU barrier retry.
- `i915_gem_pread_ioctl()` and `i915_gem_pwrite_ioctl()` implement legacy user read/write for GEM objects.
- `i915_gem_object_ggtt_pin_ww()` and `i915_gem_object_ggtt_pin()` pin an object VMA into the GGTT with placement flags.
- `i915_gem_runtime_suspend()` releases userfault mmap state and marks fence registers dirty before runtime power-down.
- `i915_gem_init()`, `i915_gem_driver_remove()`, `i915_gem_driver_release()`, `i915_gem_init_early()`, `i915_gem_cleanup_early()`, and `i915_gem_open()` drive GEM lifecycle.
- `i915_gem_drain_freed_objects()` and `i915_gem_drain_workqueue()` flush RCU/workqueue-driven GEM cleanup.

## Control Flow
Legacy pread first checks platform support, user pointer validity, handle lookup, and bounds. It tries an object-specific `ops->pread`, waits for object activity, then uses shmem reads; on `-EFAULT` or `-ENODEV` it falls back to GGTT reads. Pwrite follows similar validation, rejects read-only objects, tries object-specific pwrite, waits for all activity, optionally attempts the fast GGTT write path for non-struct-page or clflush-needed objects, then falls back to shmem writes.

The GGTT access path uses `i915_gem_gtt_prepare()` to lock the object with ww retry, set GTT domain, opportunistically pin a mappable GGTT VMA for untiled objects, or allocate a single-page mappable node and insert individual pages. Cleanup unpins pages and either clears/removes the temporary node or unpins the VMA.

GGTT pinning checks mappable aperture size, avoids expensive nonblocking displacement, obtains/creates a VMA, unbinds misplaced idle VMAs or creates a fresh VMA if pinned/active, pins with `PIN_GLOBAL`, revokes unnecessary fences for untiled objects, and waits for bind completion.

GEM init validates cache-level enum assumptions, adjusts vGPU page sizes if huge GTT is unavailable, fetches uC firmware, initializes WOPCM/PAT, initializes GGTT, applies clock-gating workarounds, initializes GTs, and registers engines. `-EIO` can wedge the GT while preserving enough state for KMS.

## Dependencies
The file depends on GEM object/page/domain helpers, GGTT/VMA helpers, runtime PM, frontbuffer invalidation/flushing, DMA reservation waits, uncore/GGTT mappings, GT init/PM/workarounds, vGPU capability checks, shrinker registration, context open/close support, and DRM ioctl/user-copy APIs.

## Integration Points
`i915_driver.c` calls GEM lifecycle functions during probe, remove, release, runtime/system PM, and file open/close. The DRM ioctl table routes GEM pread/pwrite/madvise/sw_finish/get_aperture to functions here. Display and CPU mmap paths rely on frontbuffer and userfault cleanup. VMA binding code calls GGTT pin helpers.

## Risks
Legacy pread/pwrite are disabled on most gen12+ platforms except Tiger Lake; changing this affects UABI. The GGTT fallback paths require runtime PM references and careful cache flushing. Object unbind must coordinate object locks, VM refs, RCU barriers, async unbinds, active VMAs, and shrinker constraints. GEM init error handling intentionally treats `-EIO` differently from allocation/configuration failures. Workqueue draining assumes bounded recursive RCU work.

## Test/Build Signals
Selftests are included under `CONFIG_DRM_I915_SELFTEST`. Runtime signals include GEM ioctl behavior, CPU read/write correctness, frontbuffer flushes, aperture accounting, object madvise/shrink behavior, GGTT pin/unpin correctness, vGPU page-size fallback, successful GT/GGTT init, clean file open/close, and suspend/runtime-suspend stability.
