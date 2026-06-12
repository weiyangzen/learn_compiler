# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dio/dcn32/dcn32_dio_stream_encoder.c

## Purpose
Implements DCN3.2 stream encoder behavior. It reuses many DCN3 packet/audio helpers but changes DP unblank, DSC mode programming, DIG FIFO reset, and input pixel mode for the DCN32 register model.

## Important APIs/Data Structures
- `enc32_dp_set_odm_combine()` programs `DP_PIXEL_PER_CYCLE_PROCESSING_MODE`.
- `enc32_stream_encoder_dvi_set_stream_attribute()` and `enc32_stream_encoder_hdmi_set_stream_attribute()` set TMDS attributes while accounting for removed `DIG_START`.
- `enc32_stream_encoder_dp_unblank()` computes DP M/N values, resets DP steer FIFO, explicitly enables DIG FIFO, and enables video stream.
- `enc32_dp_set_dsc_config()` reduces DSC programming to `DP_DSC_MODE`.
- `enc32_read_state()`, `enc32_set_dig_input_mode()`, `enc32_reset_fifo()`, and `enc32_enable_fifo()` manage state/FIFO details.
- `dcn32_str_enc_funcs` binds DCN32 overrides with inherited DCN3 packet and audio functions.

## Control Flow
TMDS setup optionally delegates to VBIOS encoder control, otherwise programs clock pattern only because `DIG_START` is removed. HDMI setup then configures common stream attributes, control bits, deep color, scrambling, audio infoframe enablement, and AVMUTE. DP unblank calculates Mvid/Nvid, sets pixel-per-cycle handling for YCbCr420, DSC YCbCr422, multi-OPP, or multi-pixel-per-cycle cases, disables the stream, resets steer FIFO, waits for symbol clock, resets and enables DIG FIFO, delays for priming, then enables the DP video stream and traces the source sequence.

## Dependencies
The file depends on DC BIOS types, DCN30 stream definitions, DCN32 header, register helpers, hardware shared helpers, link service, DPCD definitions, and inherited VPG/AFMT/stream helpers.

## Integration Points
Mode programming calls this through `stream_encoder_funcs` for DP, HDMI, DVI, audio, metadata, DSC PPS, and FIFO/input-mode hooks on DCN32 hardware.

## Risks
The DP unblank sequence is sensitive to register wait timing and removed `DIG_START` behavior. DSC bytes-per-pixel and slice-width inputs are intentionally ignored, so callers must use the correct generation path. Pixel-per-cycle logic must stay aligned with clock parameter calculation.

## Test/Build Signals
Build signals include missing FIFO/DSC register fields or function table members. Runtime signals include DP video enable without FIFO errors, correct YCbCr420/two-pixel handling, HDMI deep color/scrambling, DSC enable state logging, and DPCD source sequence trace.
