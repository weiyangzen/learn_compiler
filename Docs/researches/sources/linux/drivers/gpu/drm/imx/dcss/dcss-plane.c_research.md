# Research: sources/linux/drivers/gpu/drm/imx/dcss/dcss-plane.c

## Purpose
`dcss-plane.c` implements DCSS DRM plane creation, format/modifier validation, atomic checking, atomic update, and disable paths. It bridges DRM plane state to DCSS DPR, scaler, and DTG hardware state.

## Important APIs/Data Structures
The file defines common RGB formats, primary-plane Vivante tiled/supertiled modifiers, and overlay linear modifiers. Key helpers are `dcss_plane_format_mod_supported()`, `dcss_plane_can_rotate()`, `dcss_plane_is_source_size_allowed()`, `dcss_plane_atomic_check()`, `dcss_plane_atomic_set_base()`, `dcss_plane_atomic_update()`, and `dcss_plane_atomic_disable()`. The exported constructor is `dcss_plane_init()`.

## Control Flow
Plane init allocates `struct dcss_plane`, chooses modifier lists by plane type, initializes a universal plane, adds helper callbacks, creates immutable zpos, scaling-filter, and rotation properties, and maps `zpos` to `ch_num`. Atomic check rejects unsupported source sizes, scaling ratios outside `dcss_scaler_get_min_max_ratios()`, unsupported rotation/modifier combinations, and cropping on non-linear framebuffers. Atomic update short-circuits to base-address updates when only the scanout address changed; otherwise it programs DPR format/resolution/rotation/address, scaler filter and setup, DTG position and alpha, and then enables or disables DPR/scaler/DTG channel state. Atomic disable clears all three hardware stages.

## Dependencies
The file depends on DRM atomic, GEM DMA framebuffer helpers, DRM blend/rotation/scaling properties, and local DCSS block APIs from `dcss-dev.h`: DPR, scaler, and DTG programming functions. Framebuffer address calculations assume DMA GEM objects.

## Integration Points
The plane update path is the main integration point among DCSS blocks. DPR receives memory layout, modifier, rotation, and base addresses. The scaler receives source/destination sizes and filter selection. DTG receives on-screen rectangle and alpha/channel enable state. CRTC modeset state supplies display dimensions and refresh rate for validation and scaler setup.

## Risks
`dcss_plane_needs_setup()` assumes both old and new framebuffers are non-null when called; callers guard with `old_state->fb`. Address calculations differ across packed YUV, semi-planar YUV, and RGB and are sensitive to fixed-point `src` coordinates. Cropping is forbidden for non-linear modifiers but must remain aligned with DPR capabilities. Channel 0 with alpha zero is treated as disabled, which can affect composition expectations.

## Test/Build Signals
Compile-time signals include valid DCSS DPR/scaler/DTG symbols and DRM modifier constants. Runtime tests should exercise linear and Vivante-modified primary buffers, overlay rejection of non-linear modifiers, rotation combinations, NV12/NV21 base-address calculations, scaling-filter property changes, alpha on channel 0, and atomic updates that only flip base addresses.
