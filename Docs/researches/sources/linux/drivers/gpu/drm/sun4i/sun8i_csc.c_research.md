# Research: sources/linux/drivers/gpu/drm/sun4i/sun8i_csc.c

## Purpose
This file programs color-space conversion units for sun8i/sun50i mixer layers, primarily converting YUV/YVU plane content to RGB for blending.

## Important APIs/Data Structures
- `enum sun8i_csc_mode` selects off, YUV-to-RGB, or YVU-to-RGB programming.
- `ccsc_base` maps mixer CCSC layouts to per-channel base offsets.
- `yuv2rgb` and `yuv2rgb_de3` contain coefficients for limited/full range BT.601, BT.709, and for DE3 also BT.2020.
- `sun8i_csc_config()` is the exported layer-facing entry point.
- Internal setup helpers handle DE2-style CCSC and DE3 blender CSC programming.

## Control Flow
`sun8i_csc_config()` derives the mode from plane visibility and framebuffer format. Non-visible, detached, or non-YUV planes disable CSC. YVU formats swap chroma coefficient writes. DE3 layers use blender CSC control and coefficient addresses; older layouts use CCSC base offsets from the layer config.

## Dependencies
The file depends on DRM plane/framebuffer/fourcc/color encoding state, regmap writes, and mixer layout definitions from `sun8i_mixer.h`.

## Integration Points
It is called by sun8i UI/VI layer update code through the public function declared in `sun8i_csc.h`. It relies on `struct sun8i_layer` channel and configuration data.

## Risks
Coefficient table indexing assumes DRM color encoding/range enum values align with table dimensions. Unsupported or unexpected color encodings could index invalid entries. DE3 CSC units have different coefficient interpretation than older units, so table selection must follow `de_type`.

## Test/Build Signals
Build signal is successful linkage with mixer layer code. Runtime signals include correct color for NV12/NV21/YUV/YVU planes, CSC disable for RGB planes, and no out-of-range coefficient writes across supported mixer layouts.
