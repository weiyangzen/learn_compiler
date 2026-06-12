# Research: sources/linux/drivers/gpu/drm/amd/display/dc/inc/hw/transform.h

## Purpose
`transform.h` defines the scaler/transform abstraction for DPP-era display processing. It controls scaler taps, viewport/recout geometry, line-buffer depth, gamut remap, CSC, regamma/degamma LUTs, input setup, and cursor attributes.

## Important APIs/Data Structures
It defines AVI/colorimetry-related enums, quantization range enums, `graphics_gamut_adjust_type`, `xfm_grph_csc_adjustment`, `overscan_info`, `scaling_ratios`, `sharpness_adj`, `line_buffer_params`, `scl_inits`, and `scaler_data`. `transform` stores context, instance, DPP caps, and cached regamma parameters. `transform_funcs` covers reset, scaler setup, pixel storage depth, tap selection, gamut remap, OPP CSC defaults/adjustment, regamma LUT power/program/configure, regamma PWL and mode, IPP degamma/input LUT/setup/full bypass, and cursor attributes. Filter helper prototypes return scaler coefficient tables for 2- to 8-tap filters with 16 or 64 phases.

## Control Flow
Plane programming populates `scaler_data`, asks for optimal taps, programs scaler and line-buffer depth, and then applies input/output color transformations. Color flows program degamma or regamma LUTs and choose LUT RAM/mode as needed.

## Dependencies
It includes shared hardware types, DC hardware types, fixed-point math, and SPL scaler program data. It depends on `bit_depth_reduction_params` from OPP-related code and shared PWL/LUT structures.

## Integration Points
Transform/DPP code integrates with resource scaling parameter construction, IPP-like input processing, OPP-like output color programming, and cursor setup. Scaler filter functions are consumed by ASIC implementations.

## Risks
Scaler geometry and chroma viewport fields must be kept coherent for planar formats. Fixed-point ratios and tap choices affect quality and bandwidth. This header mixes legacy OPP/IPP concepts, so refactors must preserve compatibility across generations.

## Test/Build Signals
Build signals include ASIC transform implementation compatibility. Runtime signals include correct scaling, no viewport corruption, expected filter quality, valid color LUT behavior, and cursor attribute correctness.
