# Research: sources/linux/drivers/gpu/drm/display/drm_hdmi_state_helper.c

## Purpose

This file implements atomic-state helpers for HDMI connectors. It derives HDMI output format, output bpc, TMDS character rate, RGB quantization range, infoframe contents, audio infoframe updates, hotplug EDID refresh, CEC physical-address updates, and audio plug notifications.

## Important APIs/Data Structures

- `__drm_atomic_helper_connector_hdmi_reset()` initializes HDMI-related connector state defaults.
- `drm_atomic_helper_connector_hdmi_check()` validates an HDMI connector atomic state and fills derived HDMI fields.
- `drm_hdmi_connector_mode_valid()` provides generic HDMI mode validation at 8 bpc RGB.
- `drm_atomic_helper_connector_hdmi_update_infoframes()` writes or clears generated AVI, HDR DRM, SPD, audio, and HDMI vendor infoframes.
- `drm_atomic_helper_connector_hdmi_update_audio_infoframe()` and `drm_atomic_helper_connector_hdmi_clear_audio_infoframe()` update connector-global audio infoframe state.
- `drm_atomic_helper_connector_hdmi_hotplug()` and `drm_atomic_helper_connector_hdmi_force()` refresh EDID-derived state, audio plug state, and CEC physical address.
- Important state lives under `struct drm_connector_state::hdmi` and connector-level `connector->hdmi.funcs`, `connector->hdmi.infoframes`, vendor/product strings, and supported format mask.

## Control Flow

- Reset copies `connector->max_bpc` into requested limits and defaults Broadcast RGB to automatic.
- Atomic check skips disconnected or encoderless states, computes a valid output configuration, determines limited/full RGB range, generates infoframes, and marks the CRTC mode changed if broadcast RGB, output bpc, or output format changed.
- Format selection clamps requested bpc between 8 and connector maximum, tries RGB from highest bpc downward, and falls back to YCbCr 4:2:0 only if connector `ycbcr_420_allowed` is true.
- Sink support checks enforce DVI 8 bpc RGB, VIC 1 8 bpc, connector-supported format masks, YCbCr 4:2:0 mode constraints, EDID deep-color bits, and YCbCr 4:2:2 maximum bpc.
- Infoframe generation creates AVI, optional SPD, optional HDR DRM, and optional HDMI vendor infoframes from the new connector state.
- Hardware update locks `connector->hdmi.infoframes.lock`, writes new infoframes, clears old ones that are no longer set, and handles connector-global audio infoframe state.
- Hotplug update clears EDID and invalidates CEC/audio state on disconnect; on connect or force, it reads EDID through a driver callback or generic EDID read, updates connector display info, notifies audio, and sets CEC physical address.

## Dependencies

- It uses DRM atomic state accessors, connector state, EDID parsing, mode helpers, and DRM print/debug helpers.
- Shared HDMI helpers from `drm_hdmi_helper.c` compute TMDS rates and fill AVI/HDR fields.
- Audio integration depends on `drm_connector_hdmi_audio_plugged_notify()`.
- CEC integration depends on generic connector CEC physical-address helpers.
- Drivers provide `struct drm_connector_hdmi_funcs`, including infoframe writer/clear callbacks, optional `read_edid`, and optional `tmds_char_rate_valid`.

## Integration Points

- HDMI connector drivers wire `drm_atomic_helper_connector_hdmi_check()` into atomic connector checking and call update helpers from enable/audio paths.
- Driver hardware callbacks under `connector->hdmi.funcs` are the final programming interface for infoframes and TMDS-rate validation.
- EDID information in `connector->display_info` drives format selection, clock limits, HDR decisions, and vendor infoframe presence.
- ALSA HDMI codec paths use the audio infoframe helpers during prepare and shutdown, while hotplug paths keep plugged state and ELD information current.
- CEC adapter or notifier helpers receive physical address changes through generic connector CEC calls made here.

## Risks

- The default format search only tries RGB and then YCbCr 4:2:0. Although support checks exist for YCbCr 4:2:2 and 4:4:4, they are not selected by `hdmi_compute_config()`, so drivers needing those paths may require custom logic.
- Infoframe update returns `-EOPNOTSUPP` if a needed write or clear callback is missing. Driver callback tables must match advertised HDMI capabilities.
- Audio infoframe state is connector-global rather than part of each atomic connector state, so the infoframe lock is important when ALSA and modeset paths overlap.
- HDR infoframes are suppressed when `connector->max_bpc < 10`, not based on the computed output bpc. Driver expectations should match that policy.
- Hotplug has TODO comments for scrambler handling, so SCDC/scrambling restoration remains a driver responsibility outside this helper.
- The helper depends on `connector_state_get_mode()` finding a new CRTC state in the atomic transaction; incomplete state assembly can make mode-dependent paths fail.

## Test/Build Signals

- Build signal: the file exports HDMI atomic helpers and depends on DRM atomic, EDID, HDMI audio, CEC, and infoframe helper APIs.
- KUnit signal: the file documents tests under `drivers/gpu/drm/tests` matching `drm_atomic_helper_connector_hdmi_*`.
- Mode-validation signal: modes above sink or driver TMDS limits should return non-OK status; valid 8 bpc RGB modes should pass.
- Infoframe signal: debugfs infoframes should validate with `edid-decode -c` for AVI, SPD, HDR DRM, and HDMI vendor infoframes when present.
- Hotplug signal: disconnect should clear EDID, notify audio unplug, and invalidate CEC address; connect should refresh EDID, notify audio plug, and set CEC address.
