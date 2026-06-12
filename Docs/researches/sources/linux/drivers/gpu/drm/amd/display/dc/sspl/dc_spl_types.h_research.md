# Research: sources/linux/drivers/gpu/drm/amd/display/dc/sspl/dc_spl_types.h

## Purpose

This header defines the core input, scratch, and output data structures used by the SSPL scaler pipeline. It bridges high-level plane/scaler inputs to register-ready DSCL programming data, including scaler ratios, taps, viewport/recout rectangles, EASF fields, iSharp fields, and callback/debug policy structures.

## Important APIs/Data Structures

- Geometry types: `struct spl_size`, `struct spl_rect`, `struct spl_ratios`, `struct spl_inits`, and `struct spl_taps`.
- Format and mode enums: `enum spl_pixel_format`, `enum lb_memory_config`, `enum spl_rotation_angle`, `enum spl_color_space`, `enum chroma_cositing`, and `enum scl_mode`.
- `struct spl_scaler_data` is scratch data for scaler parameter calculation and holds active size, taps, viewports, recout, ratios, reciprocal ratios, and initial phases.
- `struct dscl_prog_data` is the register-ready output structure. It contains DSCL mode, black color, ratio/init/tap fields, raw filter pointers, a large set of EASF register fields, iSharp register fields, blur/scale filter pointers, and a tracked sharpness level.
- `struct spl_scratch`, `struct spl_out`, and `struct spl_in` define the main SPL working memory, output object, and input object.
- Sharpness and policy structures include `struct adaptive_sharpness`, `struct spl_sharpness_range`, `enum sharpen_policy`, `enum scale_to_sharpness_policy`, and `enum linear_light_scaling`.
- `struct spl_callbacks` currently supplies `spl_calc_lb_num_partitions()` for line-buffer partition calculation.

## Control Flow

- This header has no executable implementation, but its structure layout defines the data flow through SPL.
- Inputs arrive through `struct spl_in`, including basic source/destination rectangles, format, color space, rotation, sharpness policy, EASF preference flags, and display activity dimensions.
- Intermediate scaler state is stored in `struct spl_scaler_data` inside `struct spl_scratch`.
- Register-ready results are written to `struct dscl_prog_data` and exposed through `struct spl_out`.
- Filter selection code consumes `struct spl_scaler_data` and populates raw filter pointers in `struct dscl_prog_data`.

## Dependencies

- Includes `spl_debug.h` for assertion/debug definitions used by dependent SSPL code.
- Includes `spl_os_types.h` for Linux integer and boolean types plus namespace helpers.
- Includes `spl_fixpt31_32.h` for fixed-point ratio and init fields.
- Includes `spl_custom_float.h` for custom float conversion support used by scaler register programming code outside this header.

## Integration Points

- This is the central type contract for SSPL modules such as scaler coefficient selection, EASF setup, iSharp setup, and DSCL register programming.
- `struct dscl_prog_data` directly mirrors many hardware register fields, so hardware programming code can consume it without further conversion for many values.
- `struct spl_scaler_data` is shared by filter selection routines that need taps and ratios, including both legacy scaler filters and EASF filters.
- `struct spl_in` links display-plane metadata, adaptive sharpness controls, EASF preference flags, and debug policy into the scaler calculation path.

## Risks

- `struct dscl_prog_data` is large and register-shaped. Field naming and ordering changes can break hardware programming assumptions even when compilation succeeds.
- Many fields are raw packed register values without local validation. Bad conversions upstream can propagate directly to hardware programming.
- The type set mixes high-level policy, intermediate math, and register-ready output in one header, increasing coupling between SPL stages.
- EASF fields are numerous and direction-specific. Horizontal and vertical field mismatches are easy to introduce during maintenance.
- Some comments mark TODOs or translation dependencies, indicating parts of the contract are still tied to external policy decisions.

## Test/Build Signals

- Build signal: this header is included by most SSPL files, so type or include-order errors should surface broadly.
- Static signal: any change to `struct dscl_prog_data`, `struct spl_scaler_data`, or `struct spl_in` should trigger a review of all producers and consumers.
- Behavioral signal: tests should cover RGB and YUV formats, chroma viewports, rotation/mirroring inputs, EASF preference combinations, and adaptive sharpness policy paths.
- Integration signal: register programming tests should verify that fields written into `dscl_prog_data` map to expected hardware register writes.
