# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dio/dcn20/dcn20_stream_encoder.c

## Purpose
This file implements DCN20 stream encoder extensions on top of DCN10: HDMI packet-control layout changes, DSC configuration and PPS packet programming, dynamic metadata transmission, adaptive-sync SDP line-number programming, ODM combine, FIFO-level readback, and a revised DP unblank sequence.

## Important APIs/Data Structures
`dcn20_stream_encoder_construct` installs `dcn20_str_enc_funcs`. New helpers include `enc2_dp_set_dsc_config`, `enc2_dp_set_dsc_pps_info_packet`, `enc2_set_dynamic_metadata`, `enc2_stream_encoder_dp_set_stream_attribute`, `enc2_stream_encoder_dp_unblank`, and `enc2_get_fifo_cal_average_level`. It uses `struct dc_info_packet_128` for 128-byte DSC PPS data and `enum dynamic_metadata_mode`.

## Control Flow
HDMI info packet update maps packet indexes 0 through 7 to DCN20 split control/line registers. DSC PPS enable builds a 128-byte PPS SDP, writes it across generic packet indexes 7 through 10, sets GSP7 PPS mode and line numbers, and enables GSP7 transmission; disable clears GSP7 and PPS mode. Dynamic metadata enable programs DME source and DP or HDMI metadata packet timing, with Dolby Vision additionally setting `DOLBY_VISION_EN`. DP unblank calculates M/N, disables stream, waits for status low, toggles DIG start and steer FIFO reset, then enables stream.

## Dependencies
It includes Linux delay support, DC BIOS types, `dcn20_stream_encoder.h`, register helpers, shared hardware definitions, link service, and DPCD definitions. It reuses many DCN10 stream encoder functions.

## Integration Points
The generic `stream_encoder` interface gains DSC, metadata, ODM combine, and FIFO-level callbacks through the DCN20 function table. DCN20 still uses DCN10 implementations for core HDMI/DVI attributes, audio, blanking, immediate SDP, and pixel-format readback.

## Risks
PPS programming assumes the packet is a DP PPS type and casts payload bytes to dwords. Dynamic metadata changes require OTG master update locking according to the file comment, but locking is not performed here. Shared `DP_SEC_CNTL` enable bits can interact with audio and infoframe paths.

## Test/Build Signals
Build requires DCN20 stream fields for DSC, metadata, GSP7, and HDMI packet controls. Runtime validation should include DSC enable/PPS delivery, HDR or Dolby metadata on DP/HDMI, adaptive-sync line programming, stable DP unblank, and FIFO average readback.
