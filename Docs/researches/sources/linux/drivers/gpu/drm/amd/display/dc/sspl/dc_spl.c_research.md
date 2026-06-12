# Research: sources/linux/drivers/gpu/drm/amd/display/dc/sspl/dc_spl.c

## Purpose
This file is the core SSPL scaler parameter engine. It converts plane, stream, MPC slice, ODM slice, rotation, format, scaling-quality, EASF, and iSHARP policy inputs into `dscl_prog_data` suitable for programming display scaler hardware.

## Important APIs/Data Structures
- Public APIs are `spl_calculate_scaler_params()` and `spl_get_number_of_taps()`.
- Key input/output structures are `struct spl_in`, `struct spl_out`, `struct spl_scratch`, `struct spl_scaler_data`, and `struct dscl_prog_data`.
- Core calculated fields include recout, scaling ratios, reciprocal ratios, viewport and chroma viewport, initial filter positions, taps, scaler mode, black color, EASF coefficients, iSHARP state, and blur/scale filter pointers.
- The file uses `struct spl_rect`, `struct spl_taps`, `struct adaptive_sharpness`, `enum spl_pixel_format`, `enum linear_light_scaling`, and `enum scl_mode`.

## Control Flow
`spl_calculate_scaler_params()` calls `spl_calculate_number_of_taps()`, which zeroes scratch state, sets active dimensions, calculates recout, ratios, optional OPP recout adjustment, viewport size, and optimal taps/EASF/iSHARP enablement. If tap selection succeeds, the public path calculates filter inits and viewports, handles 3D recout offsets, clamps viewport size, writes base DSCL programming data, sets EASF data, chooses the iSHARP scale ratio, and writes iSHARP data. `spl_get_number_of_taps()` follows only the shared tap-calculation path and writes tap fields into `dscl_prog_data`.

## Dependencies
The file includes `dc_spl.h`, `dc_spl_scl_easf_filters.h`, `dc_spl_isharp_filters.h`, and `spl_debug.h`. It depends on SSPL fixed-point math, custom-float conversion, scaler filter population, EASF lookup helpers, iSHARP LUT/filter helpers, and a caller-provided `spl_calc_lb_num_partitions` callback for line-buffer partition limits.

## Integration Points
DC resource construction enables SPL on DCN42, and later scaler setup can call these public APIs to fill `dscl_prog_data` before writing hardware registers. The file integrates with filter helpers through `spl_set_filters_data()` and `spl_set_blur_scale_data()`, and with line-buffer policy through the callback stored in `spl_in`.

## Risks
The calculations are sensitive to coordinate spaces: stream source, timing active, MPC slices, ODM slices, recout, viewport, rotation, mirroring, 3D formats, and chroma cositing all interact. Incorrect slice geometry can create zero recout, viewport underrun, or sampling outside source bounds. EASF and iSHARP enabling depends on ratios, taps, format, fullscreen policy, and line-buffer capacity; policy changes can silently alter image quality or hardware mode. The max downscale assertions and null callback assumptions should be considered when constructing `spl_in`.

## Test/Build Signals
Build signals include successful linkage with fixed-point, EASF, and iSHARP helper objects. Useful runtime tests cover 1:1 bypass, RGB and YUV formats, YUV420 chroma ratios/cositing, rotations and mirror, ODM/MPC slicing, 3D side-by-side/top-bottom, downscale and upscale ratios, integer scaling, max-downscale limits, EASF on/off, iSHARP policy combinations, and line-buffer constrained tap reduction.
