# Research: sources/linux/drivers/gpu/drm/meson/meson_plane.c

## Purpose

This file implements the Meson OSD1 primary DRM plane. It handles RGB framebuffer formats, optional ARM AFBC modifiers on GXM/G12A, primary-plane scaling, alpha handling, canvas address setup, and cached VIU/OSD register state.

## Important APIs/Data Structures

- `struct meson_plane` wraps `drm_plane`, Meson private state, and an enabled flag.
- `meson_plane_helper_funcs` provides atomic check, update, and disable callbacks.
- `meson_plane_funcs` provides standard atomic plane operations and modifier validation.
- `supported_drm_formats` includes ARGB/ABGR/XRGB/XBGR8888, RGB888, and RGB565.
- `format_modifiers_afbc_gxm`, `format_modifiers_afbc_g12a`, and `format_modifiers_default` advertise SoC-appropriate AFBC and linear modifiers.
- `MESON_MOD_AFBC_VALID_BITS` constrains accepted ARM AFBC modifier bits.

## Control Flow

Atomic check allows upscaling to 5x but forbids downscaling and requires final coordinates to fit the CRTC. Atomic update locks the DRM event lock, detects AFBC on compatible SoCs, builds OSD control/state words, selects endianness and AFBC data path, chooses OSD block mode and color matrix by format, configures alpha replacement for XRGB versus ARGB, computes scaler state and interlace handling, programs source/destination rectangles, configures G12A blend scopes, records DMA address/stride/height/width, stores AFBC modifier/format and G12A decoded stride when needed, performs one-time OSD1 reset on GXM/GXL, and marks OSD1 enabled. Atomic disable resets/disables AFBC if available, clears the OSD1 blend source or old VPP postblend bit, and marks the plane disabled.

## Dependencies

The file uses DRM atomic/blend/framebuffer/GEM DMA helpers, DRM fourcc AFBC modifiers, Linux bitfield helpers, Meson VIU state, Meson registers, and `meson_osd_afbcd.h`.

## Integration Points

The plane is created by `meson_plane_create()` and stored in `priv->primary_plane`. AFBC support delegates validation and setup to `priv->afbcd.ops` from `meson_osd_afbcd.c`. Register values are cached in `priv->viu` for later commit. G12A blends through newer OSD blend registers, while older SoCs use VPP misc bits.

## Risks

Modifier support depends on both SoC compatibility and `priv->afbcd.ops`; unsupported AFBC must be rejected or decode programming will fail. The scaler path handles interlace by halving destination vertical coordinates and always enabling vertical behavior in some cases; field correctness needs display testing. Atomic disable calls reset before disable for AFBC, which may have hardware ordering implications. Error returns from `drm_universal_plane_init` are handled, but no explicit cleanup path exists after helper/property setup.

## Test/Build Signals

Build requires DRM GEM DMA helpers and AFBC modifier definitions. Runtime tests should cover all RGB formats, XRGB alpha replacement, ARGB alpha preservation, scaling and no-scaling modes, interlaced output, AFBC on GXM/G12A with valid/invalid modifiers, OSD reset on first enable, and disable behavior on both old and G12A blend paths.
