# Research: sources/linux/drivers/gpu/drm/radeon/dce6_afmt.h

## Purpose

This private header declares DCE6 audio formatter helpers for Radeon display audio. It exposes endpoint register access, AFMT SAD/speaker/latency programming, pin selection, and HDMI/DP DTO programming to the display and audio setup code that targets DCE6-era hardware.

## Important APIs/Data Structures

- Forward declarations cover `struct cea_sad`, `struct drm_connector`, `struct drm_display_mode`, `struct drm_encoder`, `struct radeon_crtc`, and `struct radeon_device`.
- `dce6_endpoint_rreg` and `dce6_endpoint_wreg` are the indexed endpoint register accessors.
- `dce6_afmt_write_sad_regs` writes EDID SAD capabilities into per-pin audio descriptor registers.
- `dce6_afmt_hdmi_write_speaker_allocation` and `dce6_afmt_dp_write_speaker_allocation` select transport mode and speaker allocation.
- `dce6_afmt_write_latency_fields` writes connector lipsync latency for the active mode.
- `dce6_afmt_select_pin` connects an encoder AFMT block to its selected audio pin.
- `dce6_hdmi_audio_set_dto` and `dce6_dp_audio_set_dto` program HDMI/DP audio DTO clocks.

## Control Flow

The header contains no executable flow. It establishes the callable surface implemented in `dce6_afmt.c`. Callers are expected to select or attach an audio pin to the encoder, then invoke AFMT programming helpers as EDID, mode, connector, and clock data become available.

The endpoint access prototypes expose the low-level index/data register mechanism, while the higher-level AFMT functions hide per-pin endpoint offsets and audio descriptor packing in the implementation.

## Dependencies

- Relies on integer aliases such as `u32` and `u8` being available from the including Radeon/kernel headers.
- Uses only forward declarations for DRM, CEA SAD, and Radeon types, so it does not force full structure definitions into every includer.
- The implementation depends on `radeon.h`, `radeon_audio.h`, `sid.h`, Linux HDMI definitions, and DRM EDID definitions.

## Integration Points

- Included by DCE6 audio formatter implementation and any Radeon display/audio code that needs to program DCE6 AFMT state.
- Bridges DRM connector/mode data, Radeon CRTC routing, and hardware endpoint programming.
- Keeps DCE6 helper declarations separate from older DCE3.2 helpers, reflecting the per-pin endpoint model introduced in newer display engines.

## Risks

- This header declares only part of the DCE6 implementation surface: `dce6_audio_get_pin` and `dce6_audio_enable` are implemented in the C file but are not declared here. Call sites must obtain prototypes elsewhere or risk declaration drift depending on the surrounding build.
- Prototype changes must remain synchronized with `dce6_afmt.c`; these helpers are hardware-facing and argument order mistakes can program the wrong endpoint or clock source.
- Because full type definitions are not included, includers must include appropriate DRM/Radeon headers before using fields from the forwarded types.

## Test/Build Signals

- Build signal: files including this header must already have `u32` and `u8` defined.
- Interface signal: compiler prototype checking should catch mismatches for endpoint access, SAD programming, speaker allocation, latency, pin selection, and DTO setup.
- Integration signal: successful DCE6 display-audio builds should resolve all declared helpers to `dce6_afmt.c` definitions.
