# Research: sources/linux/drivers/gpu/drm/display/drm_dsc_helper.c

## Purpose

This file implements shared Display Stream Compression helpers for DRM display drivers. It prepares DisplayPort DSC PPS packet headers and payloads, derives standard rate-control parameters from DSC spec tables, computes encoder rate-control timing values, and provides debug dumping for `struct drm_dsc_config`.

## Important APIs/Data Structures

- `drm_dsc_dp_pps_header_init()` fills a `struct dp_sdp_header` for DP PPS secondary data packets.
- `drm_dsc_pps_payload_pack()` serializes `struct drm_dsc_config` into `struct drm_dsc_picture_parameter_set` with the byte order and bit packing expected by sinks.
- `drm_dsc_set_const_params()`, `drm_dsc_set_rc_buf_thresh()`, `drm_dsc_setup_rc_params()`, and `drm_dsc_compute_rc_parameters()` are the main setup sequence for DSC rate-control fields.
- `struct rc_parameters` and `struct rc_parameters_data` hold spec/C-model recommended values indexed by fixed-point bpp, bpc, and `enum drm_dsc_params_type`.
- `drm_dsc_get_bpp_int()`, `drm_dsc_initial_scale_value()`, `drm_dsc_flatness_det_thresh()`, and `drm_dsc_dump_config()` expose small derived-value and diagnostics helpers.

## Control Flow

- Drivers fill mode-dependent basics in `struct drm_dsc_config`, including picture/slice dimensions, bpc, bpp, and format flags.
- Constant setup normally runs through `drm_dsc_set_const_params()`, which fills the RC model constants and selects the DSC mux word size from bpc.
- `drm_dsc_set_rc_buf_thresh()` copies the standard RC buffer thresholds and applies the special 6 bpp threshold adjustment.
- `drm_dsc_setup_rc_params()` validates bpp/bpc, chooses the relevant RC table for DSC 1.1 pre-SCR, DSC 1.2 4:4:4, 4:2:2, or 4:2:0, then copies initial delay, offset, QP limits, and range parameters.
- `drm_dsc_compute_rc_parameters()` calculates groups per line, chunk size, extra mux bits, scale intervals, final offset, non-first-line and slice BPG offsets, HRD delay, `rc_bits`, and initial decoder delay. It returns `-ERANGE` if the final offset would exceed the RC model.
- Once the config is complete, `drm_dsc_pps_payload_pack()` writes each PPS field, masks split fields, converts multi-byte values with `cpu_to_be16()`, and packs RC range entries.

## Dependencies

- DP constants and packet definitions come from `<drm/display/drm_dp_helper.h>`.
- DSC structs, masks, constants, and parameter type enums come from `<drm/display/drm_dsc_helper.h>`.
- Fixed-point formatting macros and printer helpers come from DRM core headers such as `<drm/drm_fixed.h>` and `<drm/drm_print.h>`.
- Kernel helpers used here include `BUILD_BUG_ON`, endian conversion, `DIV_ROUND_UP`, and exported-symbol infrastructure.

## Integration Points

- DP/eDP and MIPI DSI drivers can use these helpers to construct sink-visible DSC PPS state without duplicating spec packing logic.
- Sink capability parsing outside this file supplies fields such as bpc, line buffer depth, RC buffer size, picture dimensions, slice dimensions, and selected bpp.
- DP transport code consumes the initialized PPS header and packed PPS payload for secondary data packet transmission.
- Debugfs or driver logging can route a `drm_printer` into `drm_dsc_dump_config()` to inspect the negotiated DSC configuration.

## Risks

- The RC tables only cover known bpp/bpc combinations. Unsupported combinations fail with `-EINVAL`, so drivers must select advertised combinations that exist in the table.
- `bits_per_pixel` is fixed-point in sixteenths. Treating it as an integer can break table lookup, chunk-size math, and PPS packing.
- `drm_dsc_compute_rc_parameters()` assumes several prerequisite fields are already initialized. Calling it before constants, RC params, or slice geometry are set can produce invalid PPS state.
- PPS packing is highly bit-position sensitive; changes to struct layout, masks, or endian handling can produce sink decode failures that are hard to diagnose.
- Native 4:2:0 and 4:2:2 halve width-related calculations in specific places, so format flags must match the actual stream encoding.

## Test/Build Signals

- Build signal: this file exports DSC helpers used by display drivers and depends on compile-time `BUILD_BUG_ON` checks for PPS and RC array sizes.
- Unit-level signal: table lookup should return `-EINVAL` for missing bpp/bpc/type combinations and success for supported DSC C-model entries.
- Arithmetic signal: `drm_dsc_compute_rc_parameters()` should reject final offsets at or above `rc_model_size` and produce stable chunk size, HRD delay, and scale intervals for known valid modes.
- Runtime signal: link bring-up with DSC enabled should show a sink accepting the PPS payload; `drm_dsc_dump_config()` should print coherent bpp, bpc, slice, and RC values.
