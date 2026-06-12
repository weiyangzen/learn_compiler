# Research: sources/linux/drivers/gpu/drm/radeon/dce3_1_afmt.c

## Purpose

This file programs DCE 3.2 audio formatter support for Radeon HDMI/DisplayPort audio. It writes ELD/SAD audio capability registers, speaker allocation, audio DTO timing, HDMI ACR packets, audio packet controls, and AV mute state for older display engines that use endpoint register zero.

## Important APIs/Data Structures

- `dce3_2_afmt_hdmi_write_speaker_allocation` and `dce3_2_afmt_dp_write_speaker_allocation` set HDMI or DP connection mode and speaker allocation in `AZ_F0_CODEC_PIN0_CONTROL_CHANNEL_SPEAKER`.
- `dce3_2_afmt_write_sad_regs` maps `struct cea_sad` entries from EDID to audio descriptor registers for PCM, AC3, MPEG, MP3, AAC, DTS, EAC3, DTS-HD, MLP, and WMA Pro.
- `dce3_2_audio_set_dto` selects and programs DTO0 or DTO1 based on the active digital encoder, computing wallclock ratio and phase from the pixel clock.
- `dce3_2_hdmi_update_acr` writes HDMI ACR packet control and N/CTS values from `struct radeon_hdmi_acr`.
- `dce3_2_set_audio_packet` enables HDMI audio packets, 60958 channel-status updates, and audio infoframes.
- `dce3_2_set_mute` toggles `HDMI0_GC_AVMUTE`.

## Control Flow

Speaker allocation helpers read the pin speaker register, clear the opposite transport bit and allocation mask, set HDMI or DP mode, use the first SADB byte when present, and fall back to stereo allocation when absent.

SAD programming iterates a static descriptor-register-to-audio-format map. For each format, it scans all SADs, keeps the descriptor with the highest channel count, accumulates stereo PCM frequencies separately, then writes the packed descriptor value to the corresponding endpoint register.

DTO programming returns immediately if no CRTC or no DIG private data is available. It derives a ratio bucket from `clock / 24000`, chooses a phase of 24, 48, 96, or 192 MHz units, updates the selected DTO control register, writes phase/module, and selects DTO0 or DTO1 according to `dig->dig_encoder`.

HDMI ACR and packet helpers are direct register programming paths: they write the packet-control register, update N/CTS fields for 32 kHz, 44.1 kHz, and 48 kHz families, enable audio packet sending, and place infoframes on a nonzero line.

## Dependencies

- Includes `<linux/hdmi.h>` and `<drm/drm_edid.h>` for HDMI audio coding types and `struct cea_sad`.
- Includes `radeon.h`, `radeon_asic.h`, `radeon_audio.h`, and `r600d.h`.
- Uses Radeon register macros such as `RREG32_ENDPOINT`, `WREG32_ENDPOINT`, `WREG32`, `WREG32_P`, `WREG32_OR`, and `WREG32_AND`.
- Depends on encoder private data through `struct radeon_encoder` and `struct radeon_encoder_atom_dig`.

## Integration Points

- Called by Radeon audio/display setup paths after EDID parsing provides SAD and speaker-allocation data.
- Integrates with digital encoder routing through `crtc->encoder`, `to_radeon_encoder`, and `dig->dig_encoder`.
- Shares audio capability encoding macros with newer AFMT implementations, but targets DCE 3.2 register names and endpoint zero.
- HDMI packet setup integrates with mode-specific HDMI ACR calculation supplied as `struct radeon_hdmi_acr`.

## Risks

- This file assumes endpoint index zero. It does not select per-pin offsets like DCE6 code, so using it for the wrong hardware generation would program the wrong audio endpoint.
- `dce3_2_audio_set_dto` dereferences `crtc->encoder` after only checking `crtc`; callers must provide a CRTC with a valid encoder.
- SAD selection favors the highest channel count for each format while accumulating PCM stereo rates. That matches the intended register format but can hide lower-channel descriptors for non-PCM formats.
- Wrong DTO phase/module or wallclock ratio causes audio clock drift, dropouts, or missing audio.
- Packet and mute helpers take a raw register `offset`; the caller must supply the HDMI block offset that matches the encoder.

## Test/Build Signals

- Build signal: the file requires HDMI coding constants, DRM EDID SAD structures, Radeon audio macros, and DCE3/R600 register definitions.
- Runtime signal: HDMI and DP sinks should report correct speaker allocation and audio format support after EDID parsing.
- Audio timing signal: audio should remain synchronized at pixel clocks that fall into each DTO ratio bucket.
- HDMI signal: ACR packets and audio infoframes should be present after `dce3_2_set_audio_packet`, and AV mute should toggle through `dce3_2_set_mute` without disabling the stream permanently.
