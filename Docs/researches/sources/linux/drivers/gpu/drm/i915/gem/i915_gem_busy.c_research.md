# Research: sources/linux/drivers/gpu/drm/i915/gem/i915_gem_busy.c

## Purpose
`i915_gem_busy.c` implements the `DRM_I915_GEM_BUSY` ioctl. It reports whether a GEM object has active native i915 read/write fences and encodes the busy engines into the legacy uABI bitfield.

## Important APIs/Data Structures
- Entry point: `i915_gem_busy_ioctl(struct drm_device *, void *, struct drm_file *)`.
- Flag helpers: `__busy_read_flag()`, `__busy_write_id()`, `busy_check_reader()`, and `busy_check_writer()`.
- Fence handling recognizes native `i915_request` fences and `dma_fence_array` composite fences created for parallel submission.
- Uses `dma_resv_iter` to walk reservation-object fences without taking the object lock.

## Control Flow
The ioctl looks up the object under RCU by handle, initializes `args->busy` to zero, then iterates all read-usage reservation fences. Write fences are translated to both read and write busy flags because lockless activity tracking cannot guarantee the last writer is also visible as a read fence. Native i915 fences are checked against current hardware completion; non-i915 fences are ignored.

## Dependencies
- Includes `<linux/dma-fence-array.h>`, `gt/intel_engine.h`, `i915_gem_ioctls.h`, and `i915_gem_object.h`.
- Depends on i915 request helpers such as `dma_fence_is_i915()`, `to_request()`, and `i915_request_completed()`.

## Integration Points
- Called from the DRM ioctl table through `i915_gem_ioctls`.
- Shares object reservation fences with execbuf, dma-buf, domain transitions, and wait ioctl paths.
- Uses engine `uabi_class` values to encode busy state for userspace.

## Risks
- Foreign fences are intentionally ignored, so `busy` may report idle even when set-domain or wait ioctl would block on non-i915 work.
- Composite fence handling returns zero if any child is not an i915 composite request, favoring conservative native-engine reporting over global busyness.
- The uABI limits read engine flags to 16 classes through bit placement; helper assertions guard against larger ids.

## Test/Build Signals
- Build coverage comes from GEM ioctl compilation.
- Functional signals include busy ioctl tests with read/write batches, parallel submission fences, and imported dma-buf/foreign fences.
- Mismatches may show as userspace seeing idle objects while synchronization ioctls still wait.
