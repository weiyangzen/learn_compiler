# Research: sources/linux/drivers/gpu/drm/msm/msm_fb.c

## Purpose
Implements msm DRM framebuffer objects, including format validation, GEM object attachment, scanout IOVA pinning, dirtyfb behavior, debug descriptions, and stolen/regular framebuffer allocation for fbdev or boot splash use.

## Important APIs and Data Structures
`struct msm_framebuffer` embeds `struct drm_framebuffer`, stores an msm format pointer, dirtyfb refcount, per-plane IOVAs, and prepare count. Public functions include `msm_framebuffer_prepare()`, `msm_framebuffer_cleanup()`, `msm_framebuffer_iova()`, `msm_framebuffer_bo()`, `msm_framebuffer_format()`, `msm_framebuffer_create()`, `msm_alloc_stolen_fb()`, and debug-only `msm_framebuffer_describe()`.

## Control Flow
Framebuffer creation looks up GEM handles for each plane, validates format through `mdp_get_format()`, checks plane count and minimum BO sizes, rejects `MSM_BO_NO_SHARE`, fills the DRM framebuffer, and registers it. Prepare optionally increments dirtyfb usage, increments prepare count, and on first prepare pins each BO into KMS VM, storing IOVA. Cleanup decrements dirtyfb/prepare count and unpins once the last prepare is released. Dirty handling bypasses atomic dirtyfb if no attached display path requires it. Stolen allocation tries `MSM_BO_STOLEN` first, falls back to normal WC scanout memory, names the BO, and wraps it in an msm framebuffer.

## Dependencies
Depends on DRM framebuffer/GEM helpers, DRM format info, DRM damage helper, msm KMS VM, msm GEM IOVA helpers, and `mdp_get_format()`.

## Integration Points
Used by KMS plane/CRTC paths for scanout preparation and address lookup. Used by fbdev setup through `msm_alloc_stolen_fb()` and `msm_framebuffer_bo()`. Debugfs framebuffer listing calls `msm_framebuffer_describe()`.

## Risks
If prepare fails after pinning earlier planes, the function does not locally unwind already pinned planes, so callers need robust error cleanup. `prepare_count` prevents repeated pinning but requires balanced cleanup. Plane size validation must account for subsampling and offsets correctly. Rejecting `MSM_BO_NO_SHARE` is necessary because KMS maps into a shared KMS VM.

## Test and Build Signals
Runtime tests should create valid and invalid framebuffers, multi-plane formats, undersized BOs, modifiers unsupported by `mdp_get_format()`, repeated prepare/cleanup cycles, dirtyfb on paths with and without dirty tracking, and stolen allocation fallback.
