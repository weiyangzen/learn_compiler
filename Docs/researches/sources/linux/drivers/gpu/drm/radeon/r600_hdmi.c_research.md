# Research: sources/linux/drivers/gpu/drm/radeon/r600_hdmi.c

## Purpose

`r600_hdmi.c` programs HDMI audio support for R600-era display engines. It reads current audio stream parameters, updates HDMI audio infoframes, controls audio enable bits, programs ACR and DTO values, configures AVI/audio/VBI packets, handles mute, tracks audio-buffer status, and enables or disables the HDMI engine for older DCE hardware.

## Important APIs/Data Structures

- `enum r600_hdmi_color_format` names RGB and YCbCr packet color modes.
- `enum r600_hdmi_iec_status_bits` defines IEC60958 channel-status bit meanings used when reading audio status.
- `r600_audio_status()` returns a `struct r600_audio_pin` populated from `R600_AUDIO_RATE_BPS_CHANNEL` and `R600_AUDIO_STATUS_BITS`.
- `r600_audio_update_hdmi()` is a workqueue callback that updates all active digital encoders when audio parameters or buffer status change.
- `r600_audio_enable()` toggles global and per-pin audio enable bits in `AZ_HOT_PLUG_CONTROL`.
- `r600_hdmi_update_acr()`, `r600_set_avi_packet()`, `r600_set_vbi_packet()`, `r600_set_audio_packet()`, and `r600_hdmi_audio_set_dto()` program HDMI packet timing and payload registers.
- `r600_hdmi_update_audio_settings()` builds and writes an HDMI audio infoframe with Linux HDMI helpers.
- `r600_hdmi_enable()` toggles HDMI routing, AFMT IRQs, and `dig->afmt->enabled`.

## Control Flow

Audio status reading decodes channel count, bits per sample, sample rate ratio, IEC60958 status bits, and category code from audio registers. Unknown bits-per-sample values log an error and fall back to 16 bits.

`r600_audio_update_hdmi()` runs from `rdev->audio_work`, compares current hardware audio status with cached `rdev->audio.pin[0]`, stores changes, then iterates the DRM encoder list. Digital encoders are updated when audio parameters changed or when the HDMI audio buffer filled/empty status changed.

Packet programming functions write packed infoframe bytes to HDMI registers and enable continuous sending through control registers. ACR programming chooses the DCE3-specific ACR control register when needed, then writes CTS/N values for 32, 44.1, and 48 kHz families. DTO programming selects DTO0 or DTO1 based on the DIG encoder.

`r600_hdmi_update_audio_settings()` returns early unless AFMT exists and is enabled. It reads audio status, initializes and packs a kernel `hdmi_audio_infoframe`, clears test mode if set, acknowledges HDMI errors, chooses software audio-info source, writes the infoframe payload, then enables continuous/update bits.

`r600_hdmi_enable()` returns early without DIG/AFMT state. On non-DCE3 hardware, it manually enables HDMI routing for TMDSA, LVTMA, DDIA, or DVOA encoder IDs and writes `HDMI0_CONTROL`. If AFMT IRQs are installed, it enables or disables the AFMT interrupt. Finally it records the enabled state.

## Dependencies

The file includes Linux HDMI and GCD helpers, DRM Radeon UAPI headers, `radeon.h`, `radeon_asic.h`, `radeon_audio.h`, `r600.h`, `r600d.h`, and `atom.h`. It depends on DRM encoder lists, Radeon encoder/DIG/AFMT structures, HDMI infoframe helpers (`hdmi_audio_infoframe_init()` and `hdmi_audio_infoframe_pack()`), register access macros, DCE/AVIVO register fields, and Radeon AFMT IRQ helpers.

## Integration Points

The code integrates with the Radeon audio workqueue through `rdev->audio_work`, with KMS encoder state through `struct drm_encoder` and `struct radeon_encoder_atom_dig`, with AFMT interrupt handling through `radeon_irq_kms_enable_afmt()` and `radeon_irq_kms_disable_afmt()`, and with mode-setting code that calls packet/ACR/DTO setup during HDMI enable. `r600_audio_get_pin()` exposes the single audio pin used on 6xx through Northern Islands.

## Risks

Audio register fields are hardware-specific and partially reverse engineered through nearby register definitions, so bit decoding and naming may be imperfect. Infoframe writers assume packed buffers have standard HDMI header/payload layout and use fixed offsets. `r600_hdmi_update_audio_infoframe()` skips one payload byte when writing `HDMI0_AUDIO_INFO1`, so changes need to preserve intended hardware packing. Manual HDMI routing for non-DCE3 hardware is encoder-id sensitive; a wrong mapping can disable video or audio. Workqueue updates iterate encoders and touch AFMT state, so callers must ensure mode_config and encoder private data are valid.

## Test/Build Signals

Build signals include successful compilation with HDMI helpers, AFMT structures, and R600/DCE register macros. Runtime signals include HDMI audio devices appearing, audio parameter changes updating infoframes, buffer status changes triggering updates, ACR/DTO programming matching pixel clock, mute toggling AVMUTE, AFMT IRQ enable/disable balancing with HDMI state, and valid output on TMDSA/LVTMA/DDIA/DVOA paths. Error logs for unknown bits per sample or invalid encoder IDs indicate hardware-status or routing issues.
