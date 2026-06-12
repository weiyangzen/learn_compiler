# Research: sources/linux/drivers/gpu/drm/radeon/evergreen_hdmi.c

## Purpose

`evergreen_hdmi.c` programs DCE4 HDMI and DisplayPort audio/video infoframe state for Radeon Evergreen-class display hardware. It handles audio enable bits, HDMI ACR values, ELD/SAD-derived audio descriptors, speaker allocation, lipsync latency, AVI infoframes, audio DTO setup, packet controls, mute state, and HDMI/DP AFMT enablement.

## Important APIs/Data Structures

- `dce4_audio_enable()` controls global and per-pin audio enable bits in `AZ_HOT_PLUG_CONTROL`.
- `evergreen_hdmi_update_acr()` writes CTS/N values for 32 kHz, 44.1 kHz, and 48 kHz audio clocks, with behavior adjusted for deep color.
- `dce4_afmt_write_latency_fields()`, `dce4_afmt_hdmi_write_speaker_allocation()`, `dce4_afmt_dp_write_speaker_allocation()`, and `evergreen_hdmi_write_sad_regs()` program audio endpoint metadata from connector latency, speaker allocation data, and CEA SADs.
- `evergreen_set_avi_packet()` writes an already-built AVI infoframe payload to AFMT registers.
- `dce4_hdmi_audio_set_dto()` and `dce4_dp_audio_set_dto()` program audio DTO source, phase, module, and wallclock ratio.
- `dce4_set_vbi_packet()`, `dce4_hdmi_set_color_depth()`, `dce4_set_audio_packet()`, and `dce4_set_mute()` configure packet transmission details.
- `evergreen_hdmi_enable()` and `evergreen_dp_enable()` turn AFMT/secondary-stream audio packet generation on or off for a DRM encoder.

## Control Flow

Audio enablement reads `AZ_HOT_PLUG_CONTROL`, sets or clears the global audio bit and pin-specific bits according to the enable mask, and writes the register back. A null `pin` short-circuits.

HDMI setup is split into small programming steps. ACR programming chooses hardware CTS for deep color and software CTS for 8 bpc, then writes all supported sample-rate CTS/N pairs. AVI programming skips the three-byte infoframe header, packs payload bytes into AFMT registers, and enables a nonzero AVI infoframe line. Color-depth programming clears deep-color state and re-enables it only for 10 bpc or 12 bpc.

Endpoint audio metadata is written through `RREG32_ENDPOINT()` and `WREG32_ENDPOINT()`. Speaker allocation sets either HDMI or DP connection bits and defaults to stereo when no SADB is provided. SAD register programming walks a static mapping from ELD descriptor registers to HDMI audio coding types, chooses the highest-channel descriptor for each type, preserves PCM stereo frequencies, and writes the resulting descriptor values.

DTO setup uses the pixel clock and CRTC source to select audio DTO0 for HDMI and DTO1 for DP. HDMI computes a phase and wallclock ratio from the clock-to-24 MHz ratio; DP uses 512FBR mode and adjusts the clock on DCE4.1 through the dentist divider.

`evergreen_hdmi_enable()` checks for a valid encoder private DIG AFMT block. On enable it always sends AVI infoframes and only sends audio infoframes/samples if the connector reports audio support. On disable it clears sample sending and infoframe control. `evergreen_dp_enable()` similarly gates DP secondary stream audio packets on connector audio support, programs timestamp mode, optionally adjusts audio N base multiple for non-DCE6 hardware, and enables or disables the DP secondary stream engine.

## Dependencies

The file includes Linux HDMI definitions, DRM EDID structures, Radeon DRM headers, `evergreen_hdmi.h`, `radeon.h`, `radeon_asic.h`, `radeon_audio.h`, `evergreend.h`, and `atom.h`. It depends on register access macros (`RREG32`, `WREG32`, `WREG32_OR`, `WREG32_AND`, `WREG32_P`, endpoint variants), DRM connector/encoder/CRTC structures, Radeon encoder connector private data, CEA SAD structures, and DCE/AFMT/HDMI/DP register macros.

## Integration Points

These functions are display/audio backend helpers used by encoder mode-set and audio update paths. They integrate with DRM connector state for EDID audio support, latency, and speaker data; with Radeon encoder private AFMT offsets; with CRTC state for bits-per-color and DTO source selection; and with ASIC family checks such as `ASIC_IS_DCE41()` and `ASIC_IS_DCE6()`.

## Risks

Register offset correctness is critical because every write is offset from an AFMT/DIG block. Incorrect connector audio detection can either suppress valid audio or emit audio packets to a sink that should not receive them. DTO clock math affects audio/video synchronization. Deep-color ACR behavior differs from 8 bpc behavior, so bpc state must be current. Endpoint SAD mapping intentionally ignores unsupported coding types, and malformed EDID-derived data could lead to incomplete audio capability programming.

## Test/Build Signals

Build signals include successful compilation against DRM EDID, CEA SAD, and Radeon AFMT register definitions. Runtime signals include HDMI audio appearing only on audio-capable connectors, correct speaker/channel exposure to the audio codec, stable audio with 8/10/12 bpc modes, mute toggling through general-control packets, and DP audio secondary stream enablement on sinks that advertise audio. Debug messages from color-depth and HDMI enable paths provide mode-setting trace points.
