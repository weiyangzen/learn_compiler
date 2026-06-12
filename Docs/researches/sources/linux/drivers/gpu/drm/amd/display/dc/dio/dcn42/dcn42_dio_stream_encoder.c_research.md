# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dio/dcn42/dcn42_dio_stream_encoder.c

## Purpose
This file implements the DCN42 stream encoder function table and the DCN42-specific pieces of HDMI setup, packet control, DSC PPS packet handling, APG-based audio, and HDMI stream reset. It reuses DCN401 stream programming for DP, DVI, metadata, enable, input mode, read-state, unblank, and stream-link mapping.

## Important APIs/data structures
- `dcn42_dio_stream_encoder_construct()` binds a `dcn10_stream_encoder` to DCN42 functions, VPG, APG, register tables, and stream encoder instance.
- `enc42_stream_encoder_hdmi_set_stream_attribute()` sets up HDMI through VBIOS or fallback registers, then programs HDMI control, deep color, scrambling, GC/null packets, audio infoframe send, and AVMUTE.
- `enc42_stream_encoder_update_hdmi_info_packets()` writes mandatory and optional HDMI info packets through `enc3_update_hdmi_info_packet()`.
- `enc42_dp_set_dsc_pps_info_packet()` splits a 128-byte DSC PPS into four generic packets and controls GSP11/VBID line programming.
- `enc42_se_*audio*()` functions control APG clock, audio source mux, HDMI ACR values, DP audio packet registers, APG enable/disable, and mute behavior.

## Control flow
Construction installs `dcn42_str_enc_funcs`. HDMI setup optionally calls VBIOS encoder control, applies the DCN401 TMDS attribute helper, configures HDMI depth/scrambling based on timing and pixel clock, then enables packets and clears AVMUTE. HDMI info packet update disables double-buffering, enables APG clock, and writes packets in a fixed order. DP audio setup enables APG clock, selects the AZ instance, programs DP audio timing, enables DP secondary audio packets, and enables APG; disable reverses packet and APG state while preserving `DP_SEC_STREAM_ENABLE` if other secondary-packet fields remain active.

## Dependencies
The file includes DCN30/DCN32/DCN35/DCN401 stream encoder headers, DCN31 APG, register helpers, link service, and DPCD definitions. It depends on APG function pointers through `enc->apg`, inherited DCN401 functions, inherited DCN3 packet helpers, `get_audio_clock_info()`, and register macros over the DCN42 mask/shift tables.

## Integration points
DCN42 integrates with VBIOS encoder setup, VPG generic packet update for DSC PPS, APG audio generation, DP secondary-packet machinery, HDMI infoframe programming, and the shared stream encoder interface consumed by resource and link code. The DCN42 function table is a generation-specific adapter over common and inherited implementations.

## Risks
Audio paths assume `enc->apg` is valid and assert in several entry points. DSC PPS programming assumes the caller provides a 128-byte packed PPS buffer and uses fixed packet indexes 11-14 plus fixed line numbers. HDMI audio info line is written to `HDMI_INFOFRAME_CONTROL0` in this generation, unlike some older control layouts. Packet-stop code must preserve `DP_SEC_STREAM_ENABLE` when audio or other packet fields still require it.

## Test/build signals
Build should catch missing DCN42 register fields in `SE_COMMON_MASK_SH_LIST_DCN42` and unresolved inherited helper names. Runtime signals include HDMI deep-color/scrambling behavior, HDMI infoframe presence, APG audio playback/mute, DP audio enable/disable without losing non-audio packets, DSC PPS packet delivery, and successful reuse of DCN401 DP mode-set/unblank paths.
