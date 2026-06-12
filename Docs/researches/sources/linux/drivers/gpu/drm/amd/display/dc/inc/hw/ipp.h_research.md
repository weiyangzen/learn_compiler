# Research: sources/linux/drivers/gpu/drm/amd/display/dc/inc/hw/ipp.h

## Purpose
Declares the Input Pixel Processor abstraction used to program cursor state, input expansion, prescale, input LUT, and degamma for DCE-era pixel processing.

## Important APIs/Data Structures
`struct input_pixel_processor` carries `dc_context`, hardware instance, and `ipp_funcs`. `ipp_prescale_mode` and `ipp_prescale_params` describe fixed/float, signed/unsigned prescale programming. `ovl_color_space` classifies overlay RGB/YUV matrices. `struct ipp_funcs` is the driver API: cursor position/attributes, full bypass, setup, prescale, input LUT, degamma mode, degamma PWL programming, and destruction.

## Control Flow
The header defines a callback table rather than direct execution. Resource creation fills `ipp_funcs`; higher layers call setup or bypass first, then optional prescale/LUT/degamma programming, and cursor callbacks during cursor updates.

## Dependencies
Includes `hw_shared.h` for expansion and degamma enums/PWL structures and `dc_hw_types.h` for cursor and CSC types.

## Integration Points
Integrates with transform/DPP migration code: `transform.h` exposes similar IPP functions while comments note functionality moving between blocks. Plane programming code supplies surface format, input color space, and gamma data.

## Risks
The macro name `MAXTRIX_*` is misspelled but part of the interface. Null callbacks may exist on ASICs without a feature, so callers must respect hardware capability setup.

## Test/Build Signals
Compile checks validate callback signatures. Runtime signals are cursor placement, input CSC, LUT, and degamma behavior on DCE paths.
