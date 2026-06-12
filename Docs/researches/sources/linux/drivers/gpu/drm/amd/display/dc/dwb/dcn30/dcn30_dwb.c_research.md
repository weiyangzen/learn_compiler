# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dwb/dcn30/dcn30_dwb.c

## Purpose
This file implements the DCN3.0 Display Writeback Block control path: capability reporting, frame-capture setup, enable/disable/update, stereo selection, new-content signaling, and output denormalization.

## Important APIs/Data Structures
Key APIs are `dwb3_enable`, `dwb3_disable`, `dwb3_update`, `dwb3_is_enabled`, `dwb3_set_fc_enable`, `dwb3_set_stereo`, `dwb3_set_new_content`, `dwb3_config_fc`, `dwb3_set_denorm`, and `dcn30_dwbc_construct`. A local `dcn30_dwbc_funcs` table publishes these through `struct dwbc`.

## Control Flow
Enable turns on DWB, programs source/crop/capture-rate/stereo, applies HDR multiplier, gamut remap, OGAM transfer function, denorm, enables frame capture, and sets first-pixel delay. Update locks DWB registers if the caller has not already locked them, repeats configuration/color/denorm programming, then unlocks. Disable clears frame capture and writeback enable.

## Dependencies
It depends on `reg_helper`, `resource.h`, `dwb.h`, `dcn30_dwb.h`, and CM functions implemented in `dcn30_dwb_cm.c`.

## Integration Points
Higher-level writeback code calls through `dwbc_funcs`; color-management code is integrated by `dwb3_program_hdr_mult`, `dwb3_set_gamut_remap`, and `dwb3_ogam_set_input_transfer_func`.

## Risks
Register-lock ownership is conditional and must not fight callers that already locked updates. Output denorm only applies to 32bpp ARGB/RGBA formats. Incorrect crop/source dimensions can produce invalid frame capture.

## Test/Build Signals
Test enable/update/disable sequencing, update-lock preservation, crop enabled/disabled, stereo enabled/disabled, new-content bit changes, denorm fields for supported formats, and `is_enabled` readback.
