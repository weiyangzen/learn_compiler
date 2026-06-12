# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dio/dcn35/dcn35_dio_stream_encoder.c

## Purpose
Implements DCN3.5 stream encoder behavior. It reuses DCN314/DCN32 stream concepts while adding DCN35 frontend clock/enable controls, stream-to-link mapping, HDMI YCbCr422 TMDS encoding fields, and explicit FIFO state helpers.

## Important APIs/Data Structures
- `enc35_stream_encoder_dvi_set_stream_attribute()` and `enc35_stream_encoder_hdmi_set_stream_attribute()` handle TMDS setup.
- `enc35_stream_encoder_enable()` programs `DIG_FE_MODE` for DVI, HDMI, DP SST, DP MST, eDP, and virtual signals.
- `enc35_stream_encoder_dp_unblank()` computes DP M/N, resets steer FIFO, enables video, then enables FIFO through DCN314 helper sequencing.
- `enc35_stream_encoder_map_to_link()` writes `DIG_STREAM_LINK_TARGET`.
- `enc35_reset_fifo()`, `enc35_is_fifo_enabled()`, `enc35_disable_fifo()`, `enc35_enable_fifo()`, and `enc35_get_pixels_per_cycle()` manage FIFO and frontend clock state.
- `dcn35_str_enc_funcs` combines DCN35 overrides with DCN314 DSC/state/input-mode and DCN3 packet/audio helpers.

## Control Flow
HDMI setup optionally invokes VBIOS encoder control or bypass setup; in bypass mode it also enables FIFO. It then configures common stream attributes, HDMI control, deep color, scrambling, audio infoframe, AVMUTE, TMDS pixel encoding for YCbCr422, and color format. DP unblank computes M/N and pixel-per-cycle mode, disables the stream, waits for status idle, resets steer FIFO, delays for priming, enables stream, then enables the DIG FIFO as required by hardware ordering.

## Dependencies
It depends on DCN30, DCN314, DCN32, and DCN35 stream headers, register helpers, hardware shared helpers, link service, DPCD definitions, VBIOS control, AFMT callbacks, and inherited stream encoder helpers.

## Integration Points
The function table integrates with generic stream encoder users for DP/HDMI/DVI setup, packet updates, audio, DSC, dynamic metadata, frontend enable, FIFO control, stream-link mapping, and pixel-per-cycle reporting.

## Risks
DP unblank ordering differs from DCN32/DCN314: FIFO enable occurs after video stream enable per hardware notes. `enc35_stream_encoder_map_to_link()` asserts both instances are less than five, so resource assignment limits matter. HDMI YCbCr422-specific TMDS fields must match sink and mode programming.

## Test/Build Signals
Build signals include missing new function table members or register fields. Runtime signals include DP unblank without FIFO errors, HDMI YCbCr422 output, frontend mode/clock state, stream-to-link mapping, FIFO enable/disable/readback, and DSC state via DCN314 helpers.
