# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dce/dce_stream_encoder.c

## Purpose
- Implements the DCE110 stream encoder operations used by the DC core to program DisplayPort, HDMI, DVI, LVDS, info packets, link blanking, audio packetization, and OTG source selection.
- Provides the concrete `stream_encoder_funcs` table for digital encoders and a smaller analog table for DAC-style source selection.
- Translates high-level timing, color, audio, and packet requests into register writes through the DCE register helper macros and BIOS encoder-control callbacks.

## Important APIs/Data Structures
- `dce110_str_enc_funcs` wires the public `struct stream_encoder_funcs` callbacks to DCE110 implementations such as `dp_set_stream_attribute`, `hdmi_set_stream_attribute`, `update_*_info_packets`, `dp_blank`, `dp_unblank`, and audio callbacks.
- `dce110_stream_encoder_construct()` and `dce110_analog_stream_encoder_construct()` initialize `struct dce110_stream_encoder` with context, BIOS pointer, engine id, register table, shift table, and mask table.
- Info packet paths use `struct dc_info_packet` and `struct encoder_info_frame` to populate AFMT/HDMI/DP generic packet registers.
- Audio paths use `struct audio_info`, `struct audio_crtc_info`, `struct audio_clock_info`, and CEA speaker/channel mappings to program AFMT, HDMI ACR, and DP secondary audio registers.
- Display paths consume `struct dc_crtc_timing`, `struct encoder_unblank_param`, link settings, color depth, pixel encoding, and DisplayPort M/N timing data.

## Control Flow
- Construction installs function tables; later DC resource code calls the function pointers through the generic stream encoder interface.
- DP setup begins in `dce110_stream_encoder_dp_set_stream_attribute()`, normalizes interlaced timing, programs pixel encoding and component depth, derives MSA misc/colorimetry values, and writes timing parameters for the link encoder.
- HDMI/DVI/LVDS setup calls BIOS `encoder_control()` first, then programs DIG/TMDS/HDMI registers for pixel encoding, deep color, scrambling, packet generation, and audio-info packet enablement.
- Info packet updates select an AFMT generic packet slot, write packet header/body payloads, then enable or stop packet transmission through HDMI or DP control registers.
- DP blanking defers stream disable to vertical blank, polls `DP_VID_STREAM_STATUS`, then resets the steer FIFO; unblanking programs initial M/N values, starts DIG, releases FIFO reset, delays briefly, and enables the DP video stream.
- Audio setup maps audio stream source, channel allocation, HDMI ACR values, DP ATP/AIP/ASP enables, AFMT clock gating, and mute state through focused helper functions.

## Dependencies
- Depends on `dce_stream_encoder.h`, `dc_bios_types.h`, `reg_helper.h`, and `hw_shared.h`.
- Uses DC fixed-point helpers, register helper macros such as `REG_UPDATE`, `REG_SET`, `REG_WAIT`, and BIOS `encoder_control()` services.
- Assumes the register/field definitions supplied through `dce110_stream_enc_registers`, `dce_stream_encoder_shift`, and `dce_stream_encoder_mask` match the active ASIC generation.

## Integration Points
- Exposes the stream encoder backend consumed by DC resource construction and pipe programming.
- Bridges the generic stream encoder interface to BIOS encoder setup for HDMI, DVI, and LVDS modes.
- Integrates with DisplayPort MST bandwidth management via `set_throttled_vcp_size()`.
- Shares DP secondary packet state between info-frame and audio paths, so audio disable preserves `DP_SEC_STREAM_ENABLE` when other secondary packets remain active.
- Connects stream encoders to timing generators through `dig_connect_to_otg()` and reports the selected OTG through `dig_source_otg()`.

## Risks
- Register programming sequences are order-sensitive, especially DP blank/unblank, HDMI deep-color/scrambling setup, and shared secondary-packet enable bits.
- Info packet slot handling has ASIC-specific differences around generic packet conflict, frame update, and packet-control register availability.
- HDMI audio clock recovery depends on table selection and pixel clock values; bad color-depth or clock inputs can produce invalid ACR values.
- Several paths silently return after BIOS setup failure or missing audio info, so higher layers need to treat missing output/audio as possible setup failures.
- Interlaced timing is modified locally for DP; incorrect assumptions about timing format can corrupt MSA programming.

## Test/Build Signals
- Build success confirms the stream encoder ops table still matches `struct stream_encoder_funcs` and the register helper API.
- Runtime signals include successful DP/HDMI/DVI/LVDS mode set, no DP blank/unblank timeout, correct info-frame transmission, and working HDMI/DP audio.
- Useful regression coverage includes RGB/YCbCr formats, deep color, HDMI >340 MHz scrambling, DP MST VCP updates, DP audio disable while info packets remain active, and analog/DAC source selection.
