# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dsc/rc_calc_dpi.c

## Purpose
This file converts AMD RC parameters into a DRM DSC configuration, invokes DRM's RC computation helper, and copies the completed PPS fields back into AMD's `dsc_parameters` result.

## Important APIs/Data Structures
The public API is `dscc_compute_dsc_parameters`. Internal helpers are `copy_pps_fields` and `copy_rc_to_cfg`. It operates on `struct drm_dsc_config`, `struct rc_params`, and `struct dsc_parameters`.

## Control Flow
The function starts from the caller's PPS, computes `initial_scale_value` from RC model size and fullness offset, copies PPS and RC fields into a temporary DRM config, sets `mux_word_size` based on bpc, calls `drm_dsc_compute_rc_parameters`, computes `bytes_per_pixel` in u3.28 format from chunk size and slice width, copies computed PPS fields back, stores `rc_buffer_model_size`, and returns the DRM helper status.

## Dependencies
It depends on DRM DSC helper APIs, `dscc_types.h`, and `rc_calc.h`. It also uses kernel integer division helpers through `div_u64`.

## Integration Points
`dsc_prepare_config` in DCN backends calls this after `calc_rc_params` and optional overrides. The resulting PPS feeds both hardware register programming and DP PPS payload packing.

## Risks
Field-copy helpers must stay synchronized with DRM's `drm_dsc_config`. Missing a newly relevant field could create mismatches between hardware registers and transmitted PPS. Division by slice width assumes validated nonzero slice width.

## Test/Build Signals
Useful tests compare packed PPS and register values against known-good DRM DSC helper outputs. Exercise 8/10/12 bpc, native 420/422, simple 422, and override-heavy RC parameter cases.
