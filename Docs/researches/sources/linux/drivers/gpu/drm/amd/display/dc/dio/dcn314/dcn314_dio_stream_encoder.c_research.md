# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dio/dcn314/dcn314_dio_stream_encoder.c

## Purpose
Implements DCN3.14 stream encoder behavior. It adapts DCN3 stream operations to a hardware model where DIG FIFO, DP unblank, DSC mode, and input pixel mode require generation-specific register programming.

## Important APIs/Data Structures
- `enc314_reset_fifo()`, `enc314_enable_fifo()`, `enc314_disable_fifo()`, and `enc314_is_fifo_enabled()` manage `DIG_FIFO_CTRL0`.
- `enc314_dp_set_odm_combine()` programs DP pixel-per-cycle processing.
- `enc314_stream_encoder_dvi_set_stream_attribute()` and `enc314_stream_encoder_hdmi_set_stream_attribute()` program TMDS attributes and HDMI controls.
- `enc314_stream_encoder_dp_blank()` and `enc314_stream_encoder_dp_unblank()` handle DP stream disable/enable and FIFO reset.
- `enc314_dp_set_dsc_config()`, `enc314_read_state()`, and `enc314_set_dig_input_mode()` cover DSC and DIG input mode.
- `dcn314_str_enc_funcs` binds DCN314 overrides with reused DCN3 packet/audio helpers.

## Control Flow
For TMDS modes, setup either invokes VBIOS encoder control or programs bypass registers, then configures common stream attributes and HDMI-specific packet/audio controls. DP unblank computes M/N values when a link rate is known, accounts for two-pixel-per-container modes and multi-OPP/pixel-per-cycle cases, disables video, resets steer/FIFO state, enables FIFO, waits for priming, enables the DP video stream, and traces the source sequence. FIFO helpers reset and wait on `DIG_FIFO_RESET_DONE` when symbol clock is available.

## Dependencies
It depends on DC BIOS types, DCN30 stream declarations, register helpers, hardware shared helpers, link service, DPCD definitions, VPG/AFMT callbacks, and inherited DCN1/DCN2/DCN3 stream helpers.

## Integration Points
The function table integrates with mode programming for DVI, HDMI, DP, DSC, metadata, audio, stereo sync, AVMUTE, and FIFO/input-mode control on DCN314 hardware.

## Risks
The two-pixels-per-container helper is misspelled but functional; more importantly, its logic must match pixel clock parameter calculation. DP unblank sequencing is timing-sensitive, especially FIFO reset/read-start-level programming and waits for reset completion. DSC bytes-per-pixel and slice-width are no longer programmed here, so callers must not assume DCN3 behavior.

## Test/Build Signals
Build failures would point to missing register fields or function table members. Runtime signals include DP stream enable without FIFO errors, DSC state logging, HDMI scrambling/deep-color behavior, VBIOS bypass mode, and DPCD source sequence traces.
