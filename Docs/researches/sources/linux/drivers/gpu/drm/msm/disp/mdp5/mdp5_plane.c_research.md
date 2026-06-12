# Research: sources/linux/drivers/gpu/drm/msm/disp/mdp5/mdp5_plane.c

## Purpose
`mdp5_plane.c` implements DRM plane support for MDP5. It creates planes, manages MDP5-specific plane state, validates scaling/format/source-split/resource requirements, prepares and cleans framebuffers, and programs hardware source-pipe registers for scanout, scaling, CSC, pixel extension, rotation reflection, and source addresses.

## Important APIs/Data Structures
The file defines `struct mdp5_plane`, the DRM plane function table, and helper-function table. Important functions include `mdp5_plane_init()`, `mdp5_plane_atomic_check()`, `mdp5_plane_atomic_update()`, async check/update helpers, `mdp5_plane_mode_set()`, `mdp5_hwpipe_mode_set()`, `mdp5_plane_pipe()`, `mdp5_plane_right_pipe()`, and `mdp5_plane_get_flush()`. It uses `struct mdp5_plane_state` for assigned pipes, stage, and dirtyfb needs, and consumes `struct msm_format` for format-specific programming.

## Control Flow
Plane initialization allocates a universal plane, registers helper callbacks, installs rotation/alpha/blend/zpos properties, and enables framebuffer damage clips. Atomic check validates source dimensions against layer-mixer limits, requests source split when width exceeds one mixer but fits two, checks scale limits, derives required pipe caps from YUV, scaling, flips, and cursor type, and reallocates pipes/SMP blocks if required. Atomic update calls `mdp5_plane_mode_set()` for visible planes. Mode set converts fixed-point source rectangles to integer pixels, optionally splits width across two hwpipes, calculates phase steps, pixel extension, scale configuration, and reflection flags, then programs one or two hwpipes. Async update is restricted to position changes on an already allocated visible pipe and commits only the plane flush mask.

## Dependencies
The file depends on DRM atomic, blend, damage, fourcc, framebuffer, and GEM plane helpers. Internal dependencies include `mdp5_kms`, pipe assignment/release, SMP calculation, MDP format/CSC helpers, framebuffer IOVA/prepare/cleanup helpers, CRTC pipeline/CTL helpers, generated MDP5 register macros, and DRM format metadata.

## Integration Points
Plane state participates in MDP5 global pipe/SMP allocation during atomic checks. Register writes affect CTL flush masks returned by `mdp5_plane_get_flush()` and committed through CRTC/CTL code. CSC tables come from `mdp_format.c`. Framebuffer preparation interacts with MSM GEM/IOMMU and optional dirtyfb handling for command-mode displays. Async plane updates integrate with CRTC pipeline commits for cursor-like movement.

## Risks
Scaling math has hardware-specific fixed-point limits and can fail on zero dimensions or excessive downscale. Source-split assumes equal left/right widths and only varies `src_x`/`crtc_x`. Pixel extension is simplified and assumes specific filters and single-pipe configuration. CSC programming overwrites pipe op mode with CSC bits, so interaction with other op-mode fields must be considered. Async updates manually copy MDP5 plane state and restore the old framebuffer pointer, making state lifetime sensitive.

## Test/Build Signals
Test signals include format coverage for RGB and YUV planes, scale up/down at limits, flips, cursor async movement, source-split wide planes, dirtyfb command-mode paths, and successful SMP allocation changes. Build coverage requires generated MDP5 register fields, DRM helper APIs, and `mdp5_plane_formats[]` compatibility with `mdp_get_format()`.
