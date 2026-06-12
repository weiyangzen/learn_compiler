# Research: sources/linux/drivers/gpu/drm/tegra/fb.c

## Purpose
`fb.c` implements Tegra DRM framebuffer helpers. It validates GEM-backed framebuffer creation, exposes per-plane Tegra buffer objects, identifies bottom-up framebuffers, and converts DRM format modifiers into Tegra display tiling metadata.

## Important APIs/data structures
Public helpers include `tegra_fb_get_plane()`, `tegra_fb_is_bottom_up()`, `tegra_fb_get_tiling()`, `tegra_fb_alloc()`, and `tegra_fb_create()`. It uses `struct tegra_bo`, `struct tegra_bo_tiling`, DRM framebuffer objects, `struct drm_mode_fb_cmd2`, and DRM format modifier constants such as `DRM_FORMAT_MOD_NVIDIA_TEGRA_TILED` and `DRM_FORMAT_MOD_NVIDIA_16BX2_BLOCK(n)`.

## Control flow
`tegra_fb_create()` loops over all format planes, looks up each user GEM handle, computes the minimum backing size from width, height, pitch, bytes per pixel, and offset, and rejects undersized BOs. On success it delegates to `tegra_fb_alloc()`, which allocates a `struct drm_framebuffer`, fills the DRM mode fields, assigns GEM plane objects, and registers framebuffer funcs. On error it drops all looked-up GEM references.

## Dependencies
The file depends on DRM GEM framebuffer helpers, DRM format/modifier helpers, and local Tegra GEM types. It assumes `drm_get_format_info()` and the caller supply a consistent `struct drm_format_info`.

## Integration points
Display planes use `tegra_fb_get_plane()` and `tegra_fb_get_tiling()` during atomic checks and framebuffer pinning. `fbdev.c` uses `tegra_fb_alloc()` to create a kernel console framebuffer. `plane.c` consumes the resulting tiling mode and sector layout when programming display windows.

## Risks
The size calculation uses `unsigned int`, which is conventional here but means overflow must be considered for very large user-provided dimensions or pitches. Tiling conversion rejects unknown modifiers, so modifier support must stay synchronized with plane capabilities. Bottom-up detection depends on `TEGRA_BO_BOTTOM_UP`, which is a BO flag rather than framebuffer metadata.

## Test/build signals
Useful signals include framebuffer creation succeeding for supported linear, tiled, and block-linear modifiers, failure for undersized GEM objects, and DRM KMS debug messages for unknown modifiers. Compile coverage comes from Tegra DRM KMS builds.
