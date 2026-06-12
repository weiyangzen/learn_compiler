# Research: sources/linux/drivers/gpu/drm/meson/meson_overlay.c

## Purpose

This file implements the Meson VD1 overlay plane. It supports YUV packed/planar/semi-planar formats and Amlogic FBC-only YUV420 formats, computes cropping/scaling/scopes, updates canvas addresses, and programs VIU/VPP state for video overlay blending.

## Important APIs/Data Structures

- `struct meson_overlay` wraps a `drm_plane` and Meson private pointer.
- `meson_overlay_helper_funcs` provides atomic check, update, and disable callbacks.
- `meson_overlay_funcs` provides standard atomic plane functions and format-modifier validation.
- `supported_drm_formats` lists YUYV, NV12/NV21, YUV444/422/420/411/410, and Amlogic FBC YUV420 8/10-bit formats.
- `format_modifiers` lists Amlogic FBC scatter/basic with optional memory-saving plus linear.

## Control Flow

Atomic check validates scaling between 1/5x and 5x with clipping allowed. Atomic update locks the DRM event lock, detects Amlogic FBC modifiers, initializes AFBC or linear VD1 fetch state, computes scaler and visible scopes through `meson_overlay_setup_scaler_params`, sets repeat/range-map defaults, selects canvas layout and chroma subsampling control by DRM format, stores per-plane DMA addresses/strides/heights, derives AFBC header/body addresses for scatter or contiguous layouts, and marks VD1 enabled. Disable marks VD1 disabled and clears either G12A blend source controls or older VPP pre/postblend bits.

## Dependencies

The file uses DRM atomic helpers, framebuffer DMA helpers, GEM DMA objects, DRM fourcc modifiers, Linux bitfield helpers, Meson VIU/VPP state headers, and `meson_registers.h`.

## Integration Points

The plane writes cached register values into `priv->viu`; other commit paths are responsible for applying those values to hardware. It consumes canvas IDs from `priv` and interacts with G12A blend registers differently than older VPP paths. Amlogic FBC address interpretation is tied to DRM fourcc modifier layout and option bits.

## Risks

The scaler code has complex coordinate math, fixed 16.16 conversion, interlace adjustments, and crop clipping; small errors can cause out-of-bounds fetches or wrong chroma alignment. There are apparent axis-mix risks in additions such as `vd_start_lines += crop_left` and `hd_start_lines += crop_top`, so behavior should be validated against visible output. Only Amlogic FBC YUV420 modifiers are accepted, and options beyond memory-saving are rejected.

## Test/Build Signals

Build requires DRM GEM DMA and Amlogic FBC modifier definitions. Runtime tests should cover all supported formats, single/two/three-plane DMA addresses, scaling up/down, negative CRTC positions, interlaced modes, linear and Amlogic FBC modifiers, G12A blend disable, and old VPP blend disable.
