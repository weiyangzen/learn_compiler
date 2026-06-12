# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dsc/dscc_types.h

## Purpose
This header defines compact DSC calculation types shared between PPS/rate-control calculation code and hardware register programming.

## Important APIs/Data Structures
It defines `NUM_BUF_RANGES`, `struct dsc_pps_rc_range`, `struct dsc_parameters`, a forward declaration for `struct rc_params`, and the `dscc_compute_dsc_parameters` prototype.

## Control Flow
There is no local flow. The data contract is: caller supplies a partially initialized DRM DSC PPS and RC parameters, `dscc_compute_dsc_parameters` returns a completed PPS plus register-facing `bytes_per_pixel` and `rc_buffer_model_size`.

## Dependencies
It depends on DRM's `drm_dsc.h` for `struct drm_dsc_config`. The `rc_params` definition comes indirectly from the DML RC calculator through `rc_calc.h` users.

## Integration Points
`dcn20_dsc.c` and `dcn401_dsc.c` call the computation path while preparing hardware registers. `rc_calc_dpi.c` implements the exported compute function.

## Risks
`NUM_BUF_RANGES` must match both DRM DSC range arrays and AMD RC parameter expectations. Any mismatch corrupts threshold/range copying and register programming.

## Test/Build Signals
Compile coverage should ensure `NUM_BUF_RANGES` matches all users. Runtime validation should inspect PPS thresholds/range parameters and `bytes_per_pixel` for multiple bpc, bpp, and native chroma modes.
