# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dio/dcn10/dcn10_stream_encoder.c

## Purpose
This file implements the DCN10 stream encoder for DP, HDMI, and DVI streams. It programs timing attributes, generic info packets, HDMI and DP secondary data packets, DP blank/unblank sequencing, audio setup, stereo sync, OTG routing, AV mute, and pixel-format readback.

## Important APIs/Data Structures
`dcn10_stream_encoder_construct` installs `dcn10_str_enc_funcs`. Public operations include DP/HDMI/DVI attribute setters, `enc1_update_generic_info_packet`, info-packet update/stop functions, immediate SDP send, DP blank/unblank, DP/HDMI audio setup and disable, `get_audio_clock_info`, and DIG-to-OTG helpers. It uses `struct dcn10_stream_encoder`, `struct dc_crtc_timing`, `struct encoder_info_frame`, `struct audio_info`, and `struct audio_clock_info`.

## Control Flow
Generic packet update enables the AFMT clock, waits for generic memory conflicts, selects a packet index, writes header and eight payload dwords, then triggers an immediate update. DP stream attributes derive pixel encoding, component depth, MSA misc fields, and timing registers, including interlace adjustments. HDMI setup calls BIOS encoder control, sets deep color/scramble/packet behavior, and enables audio infoframes. DP unblank programs M/N values, starts DIG, releases FIFO reset, waits, and enables the stream; blank disables on vblank and resets the steer FIFO. Audio setup maps speakers to channels, programs HDMI ACR tables or DP timestamp/audio packets, and gates AFMT audio clock.

## Dependencies
It depends on `dm_services.h`, `dc_bios_types.h`, `dcn10_stream_encoder.h`, `reg_helper.h`, `hw_shared.h`, `link_service.h`, `dpcd_defs.h`, `dcn30/dcn30_afmt.h`, and audio type definitions.

## Integration Points
The generic `stream_encoder` interface uses this implementation for mode programming and packet/audio control. Link code observes DP trace source sequence calls during blank/unblank. DCN20 stream encoder reuses many DCN10 helpers.

## Risks
Packet payload writes cast byte arrays to `uint32_t *`. Several waits use fixed retry budgets. HDMI and audio behavior depends on BIOS encoder-control success. Shared `DP_SEC_CNTL` bits require careful master-enable handling so audio and infoframes do not disable each other.

## Test/Build Signals
Build requires the extensive register field set in `dcn10_stream_encoder.h`. Runtime signals include correct DP MSA values, HDMI scrambling/deep color behavior, infoframe transmission, DP blank/unblank without FIFO hangs, audio playback, and accurate pixel-format readback.
