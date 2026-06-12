# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dc_dsc.h

## Purpose
This header defines the Display Stream Compression policy and helper API used by AMD DC to parse sink DSC support, compute bandwidth ranges, choose compression settings, and report encoder/decoder capability details.

## Important APIs/Data Structures
- `struct dc_dsc_bw_range` describes feasible min/max compressed bandwidth and target bpp.
- `struct display_stream_compressor` stores DSC block instance identity plus encoder capabilities.
- `struct dc_dsc_policy` and `struct dc_dsc_config_options` carry policy choices such as forcing DSC, ODM behavior, and target bpp limits.
- Public functions include `dc_dsc_parse_dsc_dpcd`, `dc_dsc_compute_bandwidth_range`, `dc_dsc_compute_config`, `dc_dsc_stream_bandwidth_in_kbps`, and policy setters such as `dc_dsc_policy_set_max_target_bpp_limit`.

## Control Flow
Callers first parse DPCD DSC fields into decoder caps, then compute an acceptable bandwidth range for a timing and link configuration. Validation or commit code calls `dc_dsc_compute_config` to populate a `dc_dsc_config`, and bandwidth helpers are used by link/resource calculations before hardware programming.

## Dependencies
The declarations depend on `dc_types.h`, `dc_dp_types.h`, and `dc_hw_types.h` structures such as `dc`, `dc_link`, `dc_crtc_timing`, `dc_dsc_config`, and `dpcd_dsc_capabilities`.

## Integration Points
The API sits between DP/eDP capability discovery, stream validation, link bandwidth planning, ODM/resource selection, and DSC hardware programming. Policy setters provide module-level knobs that can affect all subsequent DSC decisions.

## Risks
DSC decisions are bandwidth-critical. Incorrect sink caps, bpp rounding, throughput limits, or policy overrides can produce modes that pass validation but fail on hardware. Global policy setters also create risk if tests assume default DSC behavior.

## Test/Build Signals
Compile signals are unresolved symbol or prototype mismatches in DC DSC users. Runtime signals include compressed mode validation, DPCD DSC capability logs, DSC PPS programming, link bandwidth calculations, and display stability on high-resolution/high-refresh DP modes.
