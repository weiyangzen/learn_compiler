# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dsc/dcn20/dcn20_dsc.c

## Purpose
This file implements the DCN 2.0 DSC hardware backend. It translates `dsc_config` into PPS/register values, publishes DCN20 encoder capabilities, packs PPS payloads, and enables, disables, disconnects, and reads DSC hardware state.

## Important APIs/Data Structures
The backend installs `dcn20_dsc_funcs` with `dsc2_get_enc_caps`, `dsc2_read_state`, `dsc2_read_reg_state`, `dsc2_validate_stream`, `dsc2_set_config`, `dsc2_get_packed_pps`, `dsc2_enable`, `dsc2_disable`, `dsc2_disconnect`, and `dsc2_wait_disconnect_pending_clear`. Helper APIs include `dsc_prepare_config`, `dsc_init_reg_values`, `dsc_update_from_dsc_parameters`, pixel-format/color-depth converters, PPS logging, and RC override copying.

## Control Flow
Construction wires context, instance, register tables, shifts, masks, and max image width. Configuration validation and programming call `dsc_prepare_config`, which validates input, initializes defaults, maps DC pixel format/depth to DSC enums, calculates RC parameters, invokes `dscc_compute_dsc_parameters`, updates register values, and returns OPTC-facing slice/bytes-per-pixel data. `dsc_write_to_registers` then writes DSCCIF, DSCC, PPS, interrupt, and forwarding fields.

## Dependencies
It depends on `reg_helper` macros, DRM DSC PPS packing, `dscc_types.h`, `rc_calc.h`, and declarations from `dcn20_dsc.h` and `dsc.h`.

## Integration Points
`dc_dsc.c` calls this backend through `struct dsc_funcs`; OPTC programming consumes `dsc_optc_config`; DP code can call `dsc_get_packed_pps` for the transmitted PPS payload.

## Risks
The PPS-to-register mapping is dense and field-order sensitive. Invalid dimensions, unsupported bpp, or unsupported line-buffer depth cause failure. The enable path asserts if an already-enabled DSC is connected to a different OPP pipe. The source contains duplicated-looking guard text in the disabled path, so review local source consistency before editing.

## Test/Build Signals
Build requires the generated register definitions and DRM DSC helpers. Validation should cover PPS packing, register programming for RGB/native 420/native 422/simple 422, max-width rejection, ODM slice counts, enable/disable sequencing, and readback state fields.
