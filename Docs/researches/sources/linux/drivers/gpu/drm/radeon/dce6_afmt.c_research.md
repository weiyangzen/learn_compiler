# Research: sources/linux/drivers/gpu/drm/radeon/dce6_afmt.c

## Purpose

This file implements DCE6 and DCE8 audio formatter helpers for Radeon HDMI/DisplayPort audio. Compared with the DCE3.2 path, it handles multiple audio pins through endpoint offsets, serializes indexed endpoint register access, selects pins for AFMT blocks, writes latency and SAD information, enables pin audio, and programs HDMI/DP DTO clocks.

## Important APIs/Data Structures

- `dce6_endpoint_rreg` and `dce6_endpoint_wreg` provide locked indexed endpoint register access using `rdev->end_idx_lock`.
- `dce6_audio_get_pin` refreshes connected-pin state and returns a connected audio pin not already assigned to a digital encoder.
- `dce6_afmt_select_pin` writes the selected audio pin ID into `AFMT_AUDIO_SRC_CONTROL` for the encoder's AFMT block.
- `dce6_afmt_write_latency_fields` writes video/audio lipsync values from a DRM connector and display mode.
- `dce6_afmt_hdmi_write_speaker_allocation`, `dce6_afmt_dp_write_speaker_allocation`, and `dce6_afmt_write_sad_regs` program per-pin ELD speaker and audio descriptor registers.
- `dce6_audio_enable` toggles pin hot-plug audio enable state.
- `dce6_hdmi_audio_set_dto` and `dce6_dp_audio_set_dto` program DTO0 and DTO1 respectively, with DCE8-specific DTO1 register addresses and DP reference-clock divider adjustment.

## Control Flow

Endpoint reads and writes lock `end_idx_lock`, program the endpoint index register, access the endpoint data register, and unlock. Writes use a DCE8-specific index format directly, while older DCE6 writes set `AZ_ENDPOINT_REG_WRITE_EN` and encode the register index.

Pin allocation starts with `dce6_afmt_get_connected_pins`, which reads each pin's configuration-default register and marks the pin disconnected when port connectivity equals the disconnected value. `dce6_audio_get_pin` then scans connected pins and counts current digital encoders using each pin; the first connected, unassigned pin is returned. If no connected pin was ever seen, the function logs an error and returns `NULL`.

Encoder-facing helpers first recover `struct radeon_encoder_atom_dig` from the DRM encoder and return if `dig`, `dig->afmt`, or `dig->pin` is absent. They then program the AFMT source, lipsync endpoint field, HDMI/DP speaker allocation, or SAD descriptor registers using the selected pin offset.

DTO setup separates HDMI and DP policy. HDMI uses DTO0, optionally selects the CRTC ID, and writes a 24 MHz phase over the target pixel clock. DP sets the DTO select bit for DTO1, optionally selects the CRTC ID, and on DCE8 adjusts the module clock using the decoded DP reference-clock divider before writing DCE8 DTO1 registers.

## Dependencies

- Includes `<linux/hdmi.h>` and `<drm/drm_edid.h>` for SAD and HDMI audio coding definitions.
- Includes `dce6_afmt.h`, `radeon.h`, `radeon_audio.h`, and `sid.h`.
- Uses DRM encoder lists through `rdev_to_drm(rdev)->mode_config.encoder_list`.
- Depends on Radeon audio structures such as `struct r600_audio_pin`, `struct radeon_encoder`, `struct radeon_encoder_atom_dig`, and AFMT offset/pin fields.
- Uses DCE6/SI/DCE8 register and bitfield macros for endpoint, AFMT, DCCG, and dentist divider registers.

## Integration Points

- Integrates with Radeon display encoder setup by assigning a free connected audio pin to a digital encoder and selecting that pin in the AFMT source-control register.
- Integrates with EDID audio parsing through SAD and speaker-allocation payloads.
- Integrates with DRM connector latency data and mode interlace flags for lipsync programming.
- Integrates with DCE8 clocking by decoding the DP reference-clock divider before programming DTO1.
- Provides endpoint access helpers used indirectly by `RREG32_ENDPOINT` and `WREG32_ENDPOINT` style paths in this generation.

## Risks

- Indexed endpoint access must remain serialized. Removing or weakening `end_idx_lock` can race index/data pairs across concurrent audio operations.
- Pin selection depends on the `connected` bit interpretation and current encoder assignments. Stale encoder private data or incorrect pin offsets can cause two encoders to share a pin or no pin to be selected.
- Many helpers silently return when `dig`, `afmt`, or `pin` is missing. That avoids crashes but can leave audio unprogrammed with little diagnostic output.
- DCE8 DP DTO programming changes the module clock according to `DENTIST_DISPCLK_CNTL`; incorrect divider decoding causes DP audio clock mismatch.
- Speaker allocation falls back to stereo when no SADB exists, which is conservative but may underreport real sink capability if EDID parsing failed earlier.

## Test/Build Signals

- Build signal: DCE6/SI register macros, Radeon audio structures, HDMI constants, and DRM encoder list definitions must all be available.
- Runtime signal: connected audio pins should be detected, assigned once, and written into `AFMT_AUDIO_SRC_CONTROL` for active digital encoders.
- EDID signal: SAD descriptor registers should reflect the highest-channel descriptor per audio format and PCM stereo frequency aggregation.
- Lipsync signal: interlaced and progressive modes should use the matching connector latency slot.
- Clock signal: HDMI and DP audio should remain stable on both DCE6 and DCE8 paths, especially DP modes that require dentist-divider adjustment.
