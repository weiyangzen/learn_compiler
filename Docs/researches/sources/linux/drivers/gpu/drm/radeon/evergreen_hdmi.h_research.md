# Research: sources/linux/drivers/gpu/drm/radeon/evergreen_hdmi.h

## Purpose

`evergreen_hdmi.h` is the private interface header for Evergreen/DCE4 HDMI and DisplayPort audio helpers. It exposes the functions implemented in `evergreen_hdmi.c` to the rest of the Radeon display driver without requiring those users to include the implementation file.

## Important APIs/Data Structures

The header forward-declares the external data structures used by the helper prototypes: `struct cea_sad`, `struct drm_connector`, `struct drm_display_mode`, `struct drm_encoder`, `struct r600_audio_pin`, `struct radeon_crtc`, `struct radeon_device`, and `struct radeon_hdmi_acr`.

Exported APIs include:

- Audio capability/programming helpers: `evergreen_hdmi_write_sad_regs()`, `dce4_afmt_hdmi_write_speaker_allocation()`, `dce4_afmt_dp_write_speaker_allocation()`, and `dce4_afmt_write_latency_fields()`.
- Packet and timing helpers: `evergreen_set_avi_packet()`, `evergreen_hdmi_update_acr()`, `dce4_hdmi_audio_set_dto()`, `dce4_dp_audio_set_dto()`, `dce4_set_vbi_packet()`, `dce4_hdmi_set_color_depth()`, `dce4_set_audio_packet()`, and `dce4_set_mute()`.
- Enable helpers: `dce4_audio_enable()`, `evergreen_hdmi_enable()`, and `evergreen_dp_enable()`.

## Control Flow

This header has no runtime control flow. Its compile-time flow is a conventional include guard: define `__EVERGREEN_HDMI_H__`, provide forward declarations and prototypes, and close the guard.

## Dependencies

The header intentionally avoids including heavy DRM or Radeon headers. It relies on external users including definitions for scalar types such as `u8`, `u32`, `size_t`, and `bool` before or alongside this header. Full structure definitions are only required by implementation files or callers that dereference the objects.

## Integration Points

The header is included by `evergreen_hdmi.c` and by other Radeon display code that needs to program DCE4 HDMI/DP audio blocks during encoder setup, mode setting, audio updates, or shutdown. It defines the local ABI between the Evergreen HDMI implementation and the rest of the Radeon driver.

## Risks

Prototype drift is the primary risk. If the implementation signature or expected object ownership changes without updating this header and all callers, build failures or incorrect register programming can follow. Because the header uses forward declarations, it cannot catch misuse that requires full type visibility. It also exposes low-level register-programming helpers, so callers must pass matching encoder, connector, mode, AFMT offset, and clock state.

## Test/Build Signals

The main signal is a successful build of every translation unit that includes the header. Warnings about missing scalar typedefs, incompatible pointer types, or conflicting prototypes would indicate integration problems. Runtime behavior is covered by the implementation-level HDMI/DP audio tests and mode-setting paths.
