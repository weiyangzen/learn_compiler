# Research: sources/linux/drivers/gpu/drm/sun4i/sun8i_vi_layer.h

## Purpose
This header defines VI layer register offsets and bitfields for Allwinner mixer video channels, plus the public VI layer plane initializer.

## Important APIs/Data Structures
Register macros cover layer attributes, size, coordinates, per-plane pitches, per-plane top addresses, overlay size, horizontal/vertical downscale registers for luma and chroma, and the FCC global alpha register. Attribute bits define enable, RGB/YUV mode, hardware framebuffer format offset, and DE3 alpha fields.

## Control Flow
No code executes here. The macros are consumed by `sun8i_vi_layer.c` to program layer state during DRM atomic updates.

## Dependencies
The file includes `drm_plane.h` and forward declares `struct sun8i_mixer` and `struct sun8i_layer`. Bit macros and `GENMASK()` are expected from kernel include context.

## Integration Points
VI layer implementation uses this register map for all per-plane programming. Mixer layer construction uses `sun8i_vi_layer_init_one()` to instantiate video planes.

## Risks
The VI layer has a different per-overlay register stride (`0x30`) from UI layers and supports up to three buffer planes. Offset mistakes can corrupt pitch/address programming. Downscale `N`/`M` packing affects coarse scaling and must match hardware semantics.

## Test/Build Signals
Build signals come from compiling the VI layer. Runtime signals include correct scanout for multi-plane YUV, RGB/YUV mode switching, alpha where supported, and coarse downscale behavior.
