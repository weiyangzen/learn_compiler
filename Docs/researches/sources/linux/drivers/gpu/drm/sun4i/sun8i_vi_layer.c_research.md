# Research: sources/linux/drivers/gpu/drm/sun4i/sun8i_vi_layer.c

## Purpose
This file implements DRM plane support for Allwinner VI layers, which handle RGB and YUV video inputs in the sun8i mixer pipeline.

## Important APIs/Data Structures
The public initializer is `sun8i_vi_layer_init_one()`. Atomic callbacks validate and update VI planes. Format tables differ between DE2-style hardware and DE3+ hardware, with DE3 adding alpha-capable RGB and 10-bit YUV formats. The layer uses CSC configuration, VI scaler setup, and optional FCC/global alpha support.

## Control Flow
Atomic check validates format mapping and scaling range. Atomic update disables invisible planes or writes attributes, coordinates, CSC, and per-plane buffer addresses. Coordinate setup aligns source coordinates for chroma subsampling, computes source/destination sizes and phases, enables scaling when size changes, subsampling requires chroma expansion, or fractional phases exist, and programs coarse scaling if scaler bandwidth or scanline limits require it.

## Dependencies
It depends on DRM atomic, blend, DMA framebuffer, and GEM helpers; local `sun4i_crtc`, `sun8i_csc`, `sun8i_mixer`, and `sun8i_vi_scaler`; and CRTC mixer clock rate for scaler ability estimation.

## Integration Points
Mixer initialization calls `sun8i_vi_layer_init_one()` for VI-capable channels. Atomic commits use the helper callbacks to program video layer registers, scaling, color conversion, and buffer addresses. Color encoding/range plane properties are created for YUV handling.

## Risks
Subsampled formats require coordinate alignment and chroma phase adjustment; mistakes cause color plane shifts. Coarse-scaling heuristics rely on module clock, mode timing, and configured scanline limits. DE2 FCC alpha and DE3 per-layer alpha are separate paths and can regress independently. Multi-plane DMA address programming depends on `format->num_planes` and framebuffer pitches matching hardware expectations.

## Test/Build Signals
Build coverage requires DRM color properties and local scaler/CSC APIs. Runtime testing should cover RGB and YUV formats, NV and planar formats, color encoding/range changes, alpha on supported hardware, scaler enable/disable, coarse scaling, and multi-plane buffer address updates.
