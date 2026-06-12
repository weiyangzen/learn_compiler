# Research: sources/linux/drivers/gpu/drm/drm_gem_atomic_helper.c

## Purpose

This file provides atomic modesetting helpers for GEM-backed framebuffers. It wires implicit dma-reservation synchronization into plane prepare, and it manages shadow-buffered plane state so drivers can map framebuffer GEM objects before commit-tail code copies or converts pixels.

## Important APIs/Data Structures

- `drm_gem_plane_helper_prepare_fb()` extracts dma-reservation fences from every GEM object backing a framebuffer and stores the resulting fence in `drm_plane_state.fence`.
- `struct drm_shadow_plane_state` extends `struct drm_plane_state` with framebuffer mappings in `map`, data pointers in `data`, and format-conversion state in `fmtcnv_state`.
- Shadow-plane state helpers include `__drm_gem_duplicate_shadow_plane_state()`, `drm_gem_duplicate_shadow_plane_state()`, `__drm_gem_destroy_shadow_plane_state()`, `drm_gem_destroy_shadow_plane_state()`, `__drm_gem_reset_shadow_plane()`, and `drm_gem_reset_shadow_plane()`.
- CPU-access helpers include `drm_gem_begin_shadow_fb_access()` and `drm_gem_end_shadow_fb_access()`.
- Simple-KMS adapters include `drm_gem_simple_kms_begin_shadow_fb_access()`, `drm_gem_simple_kms_end_shadow_fb_access()`, `drm_gem_simple_kms_reset_shadow_plane()`, `drm_gem_simple_kms_duplicate_shadow_plane_state()`, and `drm_gem_simple_kms_destroy_shadow_plane_state()`.

## Control Flow

- During atomic prepare, `drm_gem_plane_helper_prepare_fb()` returns early for planes without a framebuffer.
- If an explicit fence already exists in `state->fence`, the helper uses `DMA_RESV_USAGE_KERNEL`; otherwise it uses `DMA_RESV_USAGE_WRITE` for implicit synchronization.
- For each framebuffer plane, it retrieves the backing GEM object through `drm_gem_fb_get_obj()`, calls `dma_resv_get_singleton()`, and chains the new fence with any existing fence through `dma_fence_chain` when necessary.
- On success, the old plane-state fence is dropped and replaced with the collected fence. On failure, the temporary fence reference is released and the error is returned.
- Shadow-state reset destroys any existing plane state, allocates `struct drm_shadow_plane_state`, calls the atomic helper reset, and initializes format-conversion state.
- Shadow-state duplication copies base plane state with `__drm_atomic_helper_plane_duplicate_state()` and copies format-conversion state; it deliberately does not duplicate live framebuffer mappings.
- Begin/end framebuffer access maps all GEM objects with `drm_gem_fb_vmap()` into the shadow state, then unmaps them with `drm_gem_fb_vunmap()`.

## Dependencies

- DMA fence and reservation APIs provide implicit synchronization and fence chaining.
- DRM atomic helpers provide base plane-state reset, duplicate, destroy, and UAPI behavior.
- `drm_gem_framebuffer_helper.c` supplies `drm_gem_fb_get_obj()`, `drm_gem_fb_vmap()`, and `drm_gem_fb_vunmap()`.
- `drm_simple_kms_helper` integration exposes the same behavior through simple display pipe callback shapes.

## Integration Points

- GEM drivers can use `drm_gem_plane_helper_prepare_fb()` as `drm_plane_helper_funcs.prepare_fb`.
- Drivers with shadow buffers use the exported state helpers directly or through GEM shadow-plane macros declared in the corresponding headers.
- Commit-tail code reads mapped data from `to_drm_shadow_plane_state(plane->state)` after begin-access has run.
- Simple display pipe drivers can install the simple-KMS wrapper functions instead of writing plane-specific glue.

## Risks

- Explicit and implicit fencing must remain mutually coherent. The helper intentionally gives explicit fencing precedence by switching reservation usage when `state->fence` is already set.
- Missing GEM objects in framebuffer planes return `-EINVAL`; drivers must create valid GEM-backed framebuffers before using the helper.
- Shadow framebuffer mappings cannot be established from commit-tail functions because dma-buf vmap locking rules are stricter than the commit-tail context allows.
- State duplication does not copy mappings; callers that assume cloned shadow states contain valid `map` entries will use stale or null addresses.
- Fence-chain allocation failure during prepare must release the temporary fence correctly to avoid leaking fence references.

## Test/Build Signals

- Build signal: drivers using GEM plane helper callbacks or simple-KMS shadow helpers link against the exported symbols.
- Atomic commit signal: page flips with GEM-backed framebuffers should wait on the correct implicit fences when no explicit fence is supplied.
- Explicit-fence signal: atomic commits that provide an explicit fence should not be unnecessarily serialized by unrelated implicit write fences.
- Shadow-buffer signal: drivers using shadow planes should see maps populated during begin-access and cleared during end-access across duplicate/reset/destroy cycles.
