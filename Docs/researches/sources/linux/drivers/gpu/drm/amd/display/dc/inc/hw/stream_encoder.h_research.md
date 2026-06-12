# Research: sources/linux/drivers/gpu/drm/amd/display/dc/inc/hw/stream_encoder.h

## Purpose
`stream_encoder.h` defines stream encoder interfaces for DP, HDMI, DVI, LVDS, and HPO DP. Stream encoders translate CRTC timing and stream metadata into protocol-facing attributes, audio packets, info packets, DSC PPS packets, FIFO behavior, and stream-to-link mappings.

## Important APIs/Data Structures
Protocol data includes `dp_pixel_encoding_type`, `dp_component_depth`, `audio_clock_info`, `dynamic_metadata_mode`, `enc_sdp_line_num`, `encoder_info_frame`, `encoder_unblank_param`, and `encoder_set_dp_phy_pattern_param`. `stream_encoder` stores vtable, context, BIOS pointer, engine id, stream encoder instance, and VPG/AFMT/APG subblocks. `enc_state` records DSC and secondary stream packet state. `stream_encoder_funcs` covers protocol attribute setup, VCP size, HDMI/DP info packets, immediate SDP, blank/unblank, audio setup/enable/disable, stereo sync, AV mute, OTG connection, stream enable, pixel-format query, state readback, DSC config/PPS packet, dynamic metadata, ODM combine, FIFO controls, stream-to-link mapping, and pixels-per-cycle query.

HPO DP is represented by `hpo_dp_stream_encoder_state`, `hpo_dp_stream_encoder`, and `hpo_dp_stream_encoder_funcs`.

## Control Flow
A stream-enable path programs stream attributes, maps the encoder to OTG/link, sets info packets and audio, configures DSC if needed, then unblanks/enables the stream. Disable/blank paths stop packets, disable audio/FIFO, and blank or disable protocol output. HPO DP follows a parallel DP-only vtable with explicit stream/link mapping and hblank symbol width control.

## Dependencies
The header includes `audio_types.h` and `hw_shared.h`; it also uses DC link settings, CRTC timing, color-space, DSC mode, info-packet, VPG/AFMT/APG, and DC link types.

## Integration Points
It sits between timing/resource programming and link encoder/link service control. Info packet generation, audio setup, DSC, DP MST payload sizing, and HPO DP paths all converge on this interface.

## Risks
Protocol attributes must match link encoder settings and timing. DSC PPS packet timing and SDP line numbers are sensitive to stream state. HPO and non-HPO encoders have separate vtables, so shared call paths need correct object selection.

## Test/Build Signals
Build signals include vtable initializer mismatches. Runtime signals include successful DP/HDMI/DVI/eDP mode set, audio playback, info-packet compliance, DSC enablement, FIFO state, and DP blank/unblank behavior.
