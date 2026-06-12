# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dio/dcn30/dcn30_dio_stream_encoder.c

## Purpose
Implements the DCN3.0 stream encoder behavior for HDMI/DVI/DP packet programming, DSC packet handling, DP secondary-data-packet control, TMDS stream attributes, audio setup, and constructor binding.

## Important APIs/Data Structures
- `enc3_update_hdmi_info_packet()` maps packet indices to HDMI generic packet registers and VPG packet updates.
- `enc3_stream_encoder_update_hdmi_info_packets()` and `enc3_stream_encoder_stop_hdmi_info_packets()` manage HDMI AVI, HF-VSIF, gamut, vendor, SPD, HDR, VTEM, and generic packet send/continuous bits.
- `enc3_dp_set_dsc_config()` and `enc3_dp_set_dsc_pps_info_packet()` program DSC mode, bytes-per-pixel, slice width, and PPS SDP packets 11-14.
- `enc3_stream_encoder_update_dp_info_packets()` handles VSC, SPD, HDR, adaptive sync SDP packets, GSP enable bits, and `DP_SEC_STREAM_ENABLE`.
- `dcn30_str_enc_funcs` binds these helpers plus inherited DCN1/DCN2 operations into the stream encoder dispatch table.

## Control Flow
HDMI setup optionally calls VBIOS `encoder_control()` unless debug configuration bypasses it, then programs pixel attributes, HDMI control, deep color, scrambling, audio infoframe lines, and AVMUTE. DP info packet flow updates VPG packet payloads first, then enables matching GSP transmission bits and finally turns on the DP secondary stream when needed. DSC PPS flow formats a 128-byte PPS payload into four 32-byte SDP packets and aligns PPS line number with VBID6 update timing.

## Dependencies
The file depends on register helpers, DC BIOS control, VPG generic packet callbacks, AFMT audio callbacks, inherited stream encoder helpers, and timing/color/audio data structures from display core.

## Integration Points
Display mode programming uses this through `struct stream_encoder_funcs`. DP DSC, HDR metadata, adaptive sync, HDMI infoframes, DVI/HDMI stream attributes, and audio bring-up all route through this encoder once a DCN3 stream is assigned to a DIG instance.

## Risks
Packet index mapping is hardware-specific, and invalid indices only log warnings. `DP_SEC_CNTL` is shared with audio and metadata, so disabling or enabling GSP bits can affect unrelated packets. HDMI/DVI bypass mode manually resets DIG FIFO behavior; VBIOS and register-bypass paths must stay equivalent.

## Test/Build Signals
Build failures would involve function pointer signature drift or missing register fields. Runtime signals include HDMI infoframe correctness, HDR/VRR SDP delivery, DSC PPS stability, DP unblank success, audio clock setup, and link training with stream enable.
