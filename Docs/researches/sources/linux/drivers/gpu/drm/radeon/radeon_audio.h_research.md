# Research: sources/linux/drivers/gpu/drm/radeon/radeon_audio.h

## Purpose

This header defines the radeon audio abstraction shared by the common audio layer and ASIC-specific HDMI/DP audio implementations. It declares low-level endpoint operations, high-level mode/audio packet callbacks, public radeon audio lifecycle APIs, and DCE3.2 helper prototypes used across audio-related files.

## Important APIs/Data Structures

- `RREG32_ENDPOINT()` and `WREG32_ENDPOINT()` wrap endpoint read/write callbacks for audio endpoint register access.
- `struct radeon_audio_basic_funcs` holds endpoint read, endpoint write, and pin enable callbacks.
- `struct radeon_audio_funcs` holds per-encoder HDMI/DP operations: pin selection, pin lookup, latency/SAD/speaker writes, DTO programming, ACR update, VBI/color/AVI/audio packet setup, mute, mode set, and DPMS.
- Public functions include `radeon_audio_init()`, `radeon_audio_detect()`, `radeon_audio_endpoint_rreg()`, `radeon_audio_endpoint_wreg()`, `radeon_audio_get_pin()`, `radeon_audio_fini()`, `radeon_audio_mode_set()`, `radeon_audio_dpms()`, and `radeon_audio_decode_dfs_div()`.
- DCE3.2 helper prototypes expose SAD, speaker allocation, DTO, ACR, audio packet, and mute programming to other audio modules.

## Control Flow

- This file has no executable control flow; it defines callback contracts and public entry points.
- Common audio code fills `rdev->audio.funcs`, `hdmi_funcs`, and `dp_funcs` with instances matching the hardware generation.
- ASIC-specific code implements callbacks matching the signatures declared here, and common code calls through the function pointers during detect, mode set, and DPMS.

## Dependencies

- Includes `<linux/types.h>` for fixed-width types and `bool`.
- Relies on forward declarations or prior include context for DRM/radeon types such as `struct drm_encoder`, `struct drm_connector`, `struct drm_display_mode`, `struct radeon_device`, `struct radeon_crtc`, `struct r600_audio_pin`, `struct radeon_hdmi_acr`, and `struct cea_sad`.
- The callback contracts depend on DRM display-mode and EDID/CEA audio data models.

## Integration Points

- `radeon_audio.c` is the primary consumer, using the structs to select per-ASIC audio behavior.
- DCE/R600/Evergreen AFMT and HDMI/DP files implement or call the declared callbacks to share common audio setup logic.
- Encoder setup stores selected `struct radeon_audio_funcs` pointers on radeon encoder objects, so mode-set and detect code can be hardware-generation agnostic.

## Risks

- Function pointer signatures are cross-file ABI within the driver. A mismatch can compile-break or cause subtle runtime misprogramming if argument semantics change.
- Several referenced structs are not declared in this header, so include order and broader radeon header context matter for standalone inclusion.
- Callback fields are optional in practice; callers must continue checking for `NULL` before invoking generation-specific operations.

## Test/Build Signals

- Build signal: all users of the header should compile with the same callback signatures and visible type definitions.
- Integration signal: supported HDMI/DP audio paths should select valid callback tables and reach the proper ASIC-specific functions during mode set.
- Regression signal: missing forward declarations or changed struct names will surface as compile errors in audio and AFMT files.
