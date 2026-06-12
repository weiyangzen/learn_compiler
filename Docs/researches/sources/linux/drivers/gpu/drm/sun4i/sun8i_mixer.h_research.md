# Research: sources/linux/drivers/gpu/drm/sun4i/sun8i_mixer.h

## Purpose
This header defines mixer register offsets, blend/channel layout macros, hardware framebuffer format codes, sub-engine control offsets, mixer/layer configuration structures, and helper APIs for the sun8i Display Engine mixer.

## Important APIs/Data Structures
- Register macros describe global, blender, channel, CSC, and DE2/DE3/DE33 base layouts.
- Hardware format constants encode RGB and YUV framebuffer formats.
- `enum sun8i_mixer_type` distinguishes DE2, DE3, and DE33.
- `struct sun8i_layer_cfg` describes scaler, CCSC, DE type, scanline, and alpha quirks for layers.
- `struct sun8i_mixer_cfg` describes per-SoC mixer plane counts, module rate, and channel map.
- `struct sun8i_mixer` embeds `sunxi_engine`; `struct sun8i_layer` embeds `drm_plane`.
- Inline helpers compute blender regmap/base and channel base.

## Control Flow
The header has no executable control flow. Its macros and structs drive the register address calculations used by mixer, layer, CSC, scaler, and commit code.

## Dependencies
It depends on Linux clk/regmap/reset types, DRM plane types, and the common `sunxi_engine` definition.

## Integration Points
`sun8i_mixer.c`, UI/VI layer sources, CSC, and scaler code all include this header to share layout and configuration contracts. `sun8i_mixer_drm_format_to_hw()` is declared for layer format programming.

## Risks
The same logical fields have different base addresses and sizes across DE generations. Inline helpers must match the generation stored in config data. Hardware format constants overlap between RGB and YUV namespaces, so callers must know the channel type and plane format context.

## Test/Build Signals
Build signal is successful inclusion across mixer-related sources. Runtime validation appears through correct layer base addressing, DE generation-specific register writes, and display of supported RGB/YUV formats.
