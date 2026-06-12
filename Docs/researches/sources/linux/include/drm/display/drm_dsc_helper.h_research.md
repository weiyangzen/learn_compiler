# Research: sources/linux/include/drm/display/drm_dsc_helper.h

## Purpose
This header declares helper functions for initializing, computing, packing, and dumping DRM DSC configuration and DP PPS metadata.

## Important APIs/data structures
- `enum drm_dsc_params_type` selects parameter sets for DSC 1.2 4:4:4, legacy DSC 1.1 pre-SCR, DSC 1.2 4:2:2, and DSC 1.2 4:2:0.
- `drm_dsc_dp_pps_header_init()` initializes a DP PPS SDP header.
- `drm_dsc_dp_rc_buffer_size()` converts DP DSC buffer block/size fields to a byte size.
- `drm_dsc_pps_payload_pack()` packs `drm_dsc_config` into `drm_dsc_picture_parameter_set`.
- `drm_dsc_set_const_params()`, `drm_dsc_set_rc_buf_thresh()`, `drm_dsc_setup_rc_params()`, and `drm_dsc_compute_rc_parameters()` fill or compute rate-control and constant fields.
- `drm_dsc_initial_scale_value()`, `drm_dsc_flatness_det_thresh()`, and `drm_dsc_get_bpp_int()` expose derived calculations.
- `drm_dsc_dump_config()` prints a configuration through `struct drm_printer`.

## Control flow
Typical callers initialize a `drm_dsc_config`, set mode-specific geometry and bpp, call constant/RC setup helpers, compute derived RC parameters, pack the PPS payload, initialize the DP PPS header, and optionally dump the final configuration for diagnostics.

## Dependencies
It includes `drm_dsc.h` and forward declares `struct drm_printer`. The helpers operate on DSC structures and DP SDP headers declared in the included file.

## Integration points
Display drivers use these helpers when enabling DSC on DP/eDP/MST or PCON paths. The dump helper integrates with DRM debug logging. The parameter type enum connects driver mode decisions to standard DSC RC tables.

## Risks
Helpers depend on callers supplying valid mode dimensions, slice configuration, bpp, and version/native-mode flags before computation. Wrong parameter type selection can create a syntactically packed but unsupported PPS. Return values from setup/compute helpers must be checked.

## Test/build signals
Build signals are successful compilation of DSC users and availability of helper symbols. Runtime signals include successful RC computation, correct PPS bytes, accepted DSC link modes, and useful debug dumps matching configured mode/slice/bpp values.
