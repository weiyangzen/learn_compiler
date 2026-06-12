# Research: sources/linux/drivers/gpu/drm/msm/disp/mdp4/mdp4_plane.c

## Purpose
`mdp4_plane.c` implements MDP4 DRM planes, including supported formats/modifiers, framebuffer prepare/cleanup, scanout base/stride programming, scaling, color conversion, and plane allocation.

## Important APIs/Data Structures
`struct mdp4_plane` embeds `drm_plane`, stores a display name, and identifies the MDP4 pipe. Public APIs are `mdp4_plane_pipe()` and `mdp4_plane_init()`. Internal helpers include `mdp4_get_frame_format()`, `mdp4_plane_set_scanout()`, `mdp4_write_csc_config()`, and `mdp4_plane_mode_set()`.

## Control Flow
Plane prepare imports/pins framebuffer resources through DRM GEM/MSM helpers. Atomic update calls `mdp4_plane_mode_set()`, which ignores disabled state, converts Q16 source rectangles to pixels, validates 8x up/down scaling limits, selects scaler units and phase steps, writes source/destination size and position, writes scanout IOVAs/strides, programs format/unpack registers, optionally enables YUV CSC, writes op mode and phase registers, and programs tile frame size for the Samsung tiled NV12 modifier. Init chooses RGB-only or RGB+YUV formats based on pipe capabilities and allocates a primary or overlay plane.

## Dependencies
It depends on DRM atomic/damage/fourcc/framebuffer/GEM helpers, `mdp4_kms.h`, MSM framebuffer format/IOVA helpers, and shared CSC configuration helpers.

## Integration Points
`mdp4_kms.c` creates VG overlay planes and RGB primary planes. `mdp4_crtc.c` asks `mdp4_plane_pipe()` for flush and mixer-stage programming. Framebuffer cleanup pairs with prepare after atomic commits.

## Risks
`atomic_check()` currently returns success without pre-validating what `atomic_update()` can fail, so invalid scaling can only WARN at update time. Property hooks are placeholders returning `-EINVAL`. Only NV12 Samsung tiled modifier maps to a non-linear frame format. Scaling support differs by pipe but validation is generic.

## Test/Build Signals
Signals include plane allocation with correct format lists, successful framebuffer prepare/cleanup, visible RGB and YUV scanout, CSC correctness, scaling limit enforcement, and no WARNs from `atomic_update()` during normal atomic checks.
