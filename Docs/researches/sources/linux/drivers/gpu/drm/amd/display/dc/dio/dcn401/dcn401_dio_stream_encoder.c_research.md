# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dio/dcn401/dcn401_dio_stream_encoder.c

## Purpose
This file implements the DCN401 DIO stream encoder operations for HDMI, DVI, DisplayPort, dynamic metadata, stream-to-link mapping, DIG frontend enable, FIFO/input-mode setup, and DP unblank sequencing. It provides the `stream_encoder_funcs` table used by construction to bind DCN401-specific behavior while reusing many older encoder helpers.

## Important APIs/data structures
- `dcn401_dio_stream_encoder_construct()` initializes a `struct dcn10_stream_encoder` with context, BIOS, VPG, AFMT, register tables, shift/mask tables, and the DCN401 function table.
- `enc401_stream_encoder_dp_set_stream_attribute()` programs DP pixel format, MSA colorimetry, timing parameters, DSC compressed format fields, and SDP splitting.
- `enc401_stream_encoder_hdmi_set_stream_attribute()` and `enc401_stream_encoder_dvi_set_stream_attribute()` configure VBIOS encoder setup or direct register fallback paths for HDMI/DVI.
- `enc401_stream_encoder_dp_unblank()` computes initial M/N video timing values and sequences DP video stream, steer FIFO, and DIG FIFO enable.
- `enc401_set_dynamic_metadata()` controls DME, DP metadata SDP, HDMI metadata packet, and Dolby Vision enable fields.
- The static `dcn401_str_enc_funcs` table connects these APIs to the common `stream_encoder` interface.

## Control flow
Construction assigns `enc1->base.funcs` and stores all hardware register access metadata. HDMI and DVI setup first ask VBIOS to perform `ENCODER_CONTROL_SETUP` unless `avoid_vbios_exec_table` is set, then program stream attributes and protocol-specific packet/control fields. DP setup normalizes interlaced timing, derives DP pixel encoding and component depth, writes MSA misc and timing registers, and enables optional SDP splitting. DP unblank calculates M/N from pixel clock, link rate, and pixels-per-container, disables the stream, resets steer/DIG FIFOs, enables FIFO paths, and finally enables the DP video stream before tracing the source sequence.

## Dependencies
The file includes BIOS types, DCN30/DCN32/DCN35 stream encoder headers, its own DCN401 header, register helper utilities, hardware shared definitions, link service, and DPCD definitions. It depends heavily on register macros such as `REG_UPDATE`, `REG_SET`, `REG_WAIT`, `REG_READ`, and on the `dcn10_stream_encoder` layout. It also calls inherited helpers visible in the function table, including `enc1_stream_encoder_set_throttled_vcp_size`, `enc3_stream_encoder_update_hdmi_info_packets`, `enc1_stream_encoder_dp_blank`, `enc3_se_dp_audio_setup`, and `enc35_enable_fifo`.

## Integration points
The stream encoder integrates with VBIOS through `bp->funcs->encoder_control`, with audio through `enc->afmt` and inherited AFMT/audio helpers, with the link service through `link->dc->link_srv->dp_trace_source_sequence`, and with downstream link encoders through `enc401_stream_encoder_map_to_link()`. The dynamic metadata path integrates with DP secondary-data-packet transmission and HDMI metadata packet registers.

## Risks
The file is register-sequencing sensitive: DP unblank waits, delays, and FIFO reset order must match hardware expectations. Pixel-format translation has several DSC and YCbCr edge cases, including two-pixels-per-container handling for YCbCr420 and YCbCr422 DSC. HDMI setup differs depending on VBIOS availability; direct-register fallback must remain consistent with link encoder setup. Dynamic metadata line references are hard-coded and comments note DRR cases may need OTG SOF instead of default references.

## Test/build signals
Useful build signals are successful AMD display driver compilation with DCN401 enabled and no missing register fields from `SE_COMMON_MASK_SH_LIST_DCN401`. Runtime signals include HDMI/DVI mode set success, DP video unblank without FIFO underflow/overflow, correct DSC PPS/metadata state in `enc401_read_state()`, and working audio infoframe immediate update when HDMI audio is enabled.
