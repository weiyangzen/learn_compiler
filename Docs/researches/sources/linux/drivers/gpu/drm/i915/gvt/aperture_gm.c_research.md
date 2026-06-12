# Research: sources/linux/drivers/gpu/drm/i915/gvt/aperture_gm.c

## Purpose
`aperture_gm.c` allocates and frees per-vGPU graphics memory aperture, hidden GM ranges, and hardware fence registers from host i915 resources. It also writes and clears the physical fence registers assigned to a vGPU.

## Important APIs and Data Structures
Public APIs are `intel_vgpu_alloc_resource()`, `intel_vgpu_free_resource()`, `intel_vgpu_reset_resource()`, and `intel_vgpu_write_fence()`. Internal helpers split allocation into `alloc_resource()`, `alloc_vgpu_gm()`, `alloc_vgpu_fence()`, and corresponding free paths. It uses `struct intel_vgpu`, `struct intel_gvt`, `struct intel_vgpu_config`, `drm_mm_node` fields for low/high GM, and `struct i915_fence_reg` pointers in `vgpu->fence.regs`.

## Control Flow
Resource allocation first validates requested low GM, high GM, and fence counts, checks remaining global GVT capacity, updates accounting, inserts low and high nodes into the GGTT address space, then reserves host fence registers. Failure rolls back in reverse order. Freeing removes GGTT nodes, clears/unreserves fences, and subtracts accounting. Reset clears assigned fence registers while holding runtime PM.

## Dependencies
The file depends on host GGTT mutex protection, `i915_gem_gtt_insert()`, runtime PM wakerefs, `mmio_hw_access_pre/post()`, and fence reservation helpers from `gt/intel_ggtt_fencing.h`. It uses GVT resource macros such as `vgpu_aperture_sz()`, `gvt_hidden_gmadr_base()`, and `HOST_LOW_GM_SIZE`.

## Integration Points
vGPU creation calls `intel_vgpu_alloc_resource()` before exposing a guest device. vGPU teardown and reset call the free/reset APIs. Fence writes integrate with guest MMIO emulation and tiled surface handling by translating vGPU fence numbers to reserved host fence register IDs.

## Risks
Global accounting uses requested sizes while node sizes are page-aligned, so allocation policy must remain consistent with GVT sizing macros. Fence operations require runtime PM and GGTT mutex protection. Partial allocation paths must remain correct to avoid leaking host GGTT ranges or fence registers.

## Test and Build Signals
Runtime signals include `gvt_err()` messages for insufficient resources, failed GGTT insertion, or fence exhaustion. Successful vGPU creation/teardown and reset without leaked resources are the main functional signals.
