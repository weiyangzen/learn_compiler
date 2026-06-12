# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hpo/dcn31/dcn31_hpo_dp_stream_encoder.c

## Purpose
Implements the DCN3.1 HPO DP stream encoder for DP 128b/132b output. It enables and blanks/unblanks video streams, programs main stream attributes and MSA packets, manages SDP/info packets including DSC PPS, maps streams to link encoders, controls DP audio packet flow, and reads stream state.

## Important APIs and Data Structures
- `dcn31_hpo_dp_stream_enc_enable_stream()`, `dp_unblank()`, `dp_blank()`, and `disable()` control stream encoder reset, FIFOs, video stream enable, SDP stream enable, and clocks.
- `dcn31_hpo_dp_stream_enc_set_stream_attribute()` converts `dc_crtc_timing`, color space, compression, and double-buffer flags into pixel format and MSA registers.
- `dcn31_hpo_dp_stream_enc_update_dp_info_packets()` and `stop_dp_info_packets()` manage VSC, SPD, HDR static metadata, and adaptive sync packets through VPG.
- `dcn31_hpo_dp_stream_enc_set_dsc_pps_info_packet()` writes packed DSC PPS across generic packet slots 11-14.
- Audio helpers route AZ instance, enable APG, and control ASP/ATP/AIP packet bits.
- `dcn30_str_enc_funcs` installs this behavior in the HPO stream encoder function table.

## Control Flow
Stream enable turns on clocks, asserts and deasserts reset with waits, then enables idle generation. Unblank selects stream source, enables video, resets/enables pixel-to-symbol and clock-ramp FIFOs, enables CRC, then enables FIFO flow. Blank disables video, waits for status low, disables SDP and FIFOs. Attribute programming rejects interlace, sets double buffering, maps pixel encoding/depth/color space into DP misc bits, computes active starts and dimensions, then writes MSA0-MSA8.

## Dependencies
The file depends on DC BIOS types, its header, register helpers, `dc.h`, VPG and APG function tables, `dc_crtc_timing`, `encoder_info_frame`, DSC PPS packets, and DP infoframe constants.

## Integration Points
Resource construction calls `dcn31_hpo_dp_stream_encoder_construct()` with VPG/APG blocks and register metadata. Link programming maps stream encoder instances to link encoder instances, and higher display paths call the `hpo_dp_stream_encoder_funcs` callbacks during mode set, blanking, DSC, audio, and infoframe updates.

## Risks
Interlaced modes are not supported and break to debugger. The MSA packing relies on 8-bit lane fields and timing values fitting expected DP field widths. DSC PPS programming assumes a 128-byte packed PPS buffer. Audio setup asserts `enc->apg` but still depends on valid APG function pointers. Some packet indices are reserved by convention.

## Test and Build Signals
Build coverage requires all register fields in the header to exist for target ASIC tables. Runtime signals include successful DP2 mode set/unblank/blank, correct MSA on sinks, VSC/HDR/adaptive sync SDP visibility, DSC PPS transmission, audio packet enable/disable, and accurate stream state readback.
