# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dio/dcn20/dcn20_stream_encoder.h

## Purpose
Declares the DCN2.0 stream encoder interface and the register/field lists needed by generated register tables. The header extends the DCN1.0 stream encoder with HDMI generic packet slots, DisplayPort DSC controls, dynamic metadata engine controls, Dolby Vision, pixel-combine, and SDP-splitting fields.

## Important APIs/Data Structures
- `SE_DCN2_REG_LIST(id)` adds DCN2-specific HDMI, DP DSC, DME, metadata, and SDP framing registers on top of the common stream encoder register set.
- `SE_COMMON_MASK_SH_LIST_DCN20(mask_sh)` enumerates register fields used by DCN2 stream encoder code, including HDMI generic packet controls 0-7, DSC fields, VBID6 line programming, metadata packet controls, Dolby Vision, and `DP_SST_SDP_SPLITTING`.
- `dcn20_stream_encoder_construct()` initializes a `struct dcn10_stream_encoder` with DCN2 register, shift, and mask tables.
- Exported helpers include DP stream attribute programming, DP unblank, dynamic metadata control, and FIFO calibration average readout.

## Control Flow
This file has no executable body. Runtime flow is established by C files that include this header, instantiate the register lists, call the constructor, and later dispatch through `struct stream_encoder_funcs` entries that map to the declared `enc2_*` helpers.

## Dependencies
It depends directly on `stream_encoder.h` and `dcn10/dcn10_stream_encoder.h`, and indirectly on DC core types such as `dc_context`, `dc_bios`, `dc_crtc_timing`, `dc_link`, `encoder_unblank_param`, and `dynamic_metadata_mode`.

## Integration Points
The macros are consumed by ASIC-specific register table definitions. The function declarations are used by later DCN generations that reuse DCN2 stream behavior, particularly DP attribute setup, DP unblank, dynamic metadata, and FIFO calibration hooks.

## Risks
Register-list omissions break compile-time table initialization or runtime register programming for DSC, metadata, or HDMI packets. Because this header layers on DCN1.0 structures, shifts and masks must stay aligned with the register definitions used by each including generation.

## Test/Build Signals
Build failures would show missing struct fields, missing prototypes, or invalid generated register initializers. Runtime signals would appear as broken DSC enablement, missing HDR/dynamic metadata, HDMI packet loss, or DP unblank failures on DCN2-derived hardware.
