# Research: sources/linux/drivers/gpu/drm/sun4i/sun8i_vi_scaler.h

## Purpose
This header defines the Allwinner VI scaler register map, size/scale constants, DE2/DE3/DE33 base offsets, control bits, and scaler setup APIs.

## Important APIs/Data Structures
Constants define VI scaler unit bases and sizes, scale limits, 20-bit scale/phase fractions, 32 coefficients per table segment, and packed size format. Register macros cover control, DE3 scale mode, thresholds, output size, luma/chroma sizes, steps, phases, and coefficient banks.

## Control Flow
The header has no executable flow. It supplies the address and numeric contract for `sun8i_vi_scaler.c` and for DRM atomic check scale limits in VI/UI layer code.

## Dependencies
It includes DRM fourcc definitions and `sun8i_mixer.h`. Function declarations depend on `struct sun8i_layer` and `struct drm_format_info`.

## Integration Points
VI layer setup calls `sun8i_vi_scaler_setup()` and `sun8i_vi_scaler_enable()`. DE33 UI layers also use this scaler interface. Hardware generation support is integrated through base offset macros and DE3 scale-mode definitions.

## Risks
Several `SUN50I_SCALER_VSU_*` threshold macros exist but are not programmed by the current implementation, so future edge-directed scaling work must validate masks and shifts before use. Scale constants bridge DRM's 16.16 checks and 20-bit hardware representation.

## Test/Build Signals
Compilation validates register macro availability. Runtime tests should confirm register programming for DE2, DE3, and DE33, including chroma coefficient banks and scale-mode selection.
