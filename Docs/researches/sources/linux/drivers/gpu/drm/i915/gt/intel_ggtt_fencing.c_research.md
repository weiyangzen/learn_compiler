# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_ggtt_fencing.c

## Purpose
`intel_ggtt_fencing.c` manages i915 hardware fence registers, which are GGTT detiling windows rather than DMA fence synchronization objects. It allocates and reuses scarce fence registers, writes generation-specific fence register formats, handles fence revocation and reservation, restores state after resume/reset, and implements legacy tiling swizzle detection and bit-17 page fixups.

## Important APIs/data structures
Important public functions are `i915_vma_revoke_fence()`, `__i915_vma_pin_fence()`, `i915_vma_pin_fence()`, `i915_reserve_fence()`, `i915_unreserve_fence()`, `intel_ggtt_restore_fences()`, `i915_gem_object_do_bit_17_swizzle()`, `i915_gem_object_save_bit_17_swizzle()`, `intel_ggtt_init_fences()`, `intel_ggtt_fini_fences()`, and `intel_gt_init_swizzling()`. `struct i915_fence_reg` lives in the header and tracks the assigned VMA, active use, pin count, dirty bit, tiling, stride, start, size, and list membership.

## Control flow
Initialization detects bit-6 swizzling, determines the platform fence count, allocates `ggtt->fence_regs`, links them on the LRU list, and writes zeroed register state. Pinning a fence either reuses the VMA's existing fence, finds a free or idle fence, or steals one after active use completes. `fence_update()` validates map-and-fenceability, waits on old active users, revokes CPU GTT mmaps when stealing, writes the platform register if the device is awake, and attaches the fence to the new VMA. Revocation clears software state and writes the register when runtime PM says hardware is active. Swizzle save/restore records page bit 17 and swaps 64-byte halves when physical placement changes.

## Dependencies
The file depends on uncore register access, runtime PM, GEM VMA/object tiling metadata, scatter-gather page iteration, display pending framebuffer unpin checks, vGPU fence availability, MCHBAR and display swizzle registers, and GGTT aperture state.

## Integration points
Fences are used by GTT mmaps, legacy display requirements, blitter paths on older GPUs, frontbuffer compression interactions, vGPU fence reservation, suspend/resume, and tiling ioctl behavior via swizzle state.

## Risks
Fence registers are scarce and overlapping or stale registers can cause undefined hardware behavior. Runtime suspend intentionally defers some clears, so callers must hold wakerefs when acquiring fences. Swizzle detection has legacy chipset quirks; unknown swizzling pins pages and reports a safer mode. Waiting while holding VM mutexes is noted as imperfect and can affect latency.

## Test/build signals
Runtime signals include successful fence allocation under tiled GTT mappings, correct LRU reuse, no overlapping fence warnings, stable suspend/resume fence restoration, vGPU reservation behavior, and tiling/swizzle tests on pre-gen8 hardware. Build coverage checks register macro availability across generations.
