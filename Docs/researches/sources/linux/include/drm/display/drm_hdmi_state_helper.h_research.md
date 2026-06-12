# Research: sources/linux/include/drm/display/drm_hdmi_state_helper.h

## Purpose
This header declares atomic-state helpers for DRM HDMI connectors. It centralizes HDMI connector state reset, validation, infoframe updates, hotplug/force handling, audio infoframe updates, and connector mode validation.

## Important APIs/data structures
- `__drm_atomic_helper_connector_hdmi_reset()` initializes HDMI-specific connector state.
- `drm_atomic_helper_connector_hdmi_check()` validates HDMI connector state during an atomic update.
- `drm_atomic_helper_connector_hdmi_update_audio_infoframe()` and `drm_atomic_helper_connector_hdmi_clear_audio_infoframe()` manage audio infoframe state.
- `drm_atomic_helper_connector_hdmi_update_infoframes()` updates HDMI infoframes for an atomic state.
- `drm_atomic_helper_connector_hdmi_hotplug()` and `drm_atomic_helper_connector_hdmi_force()` react to connector status changes.
- `drm_hdmi_connector_mode_valid()` validates a display mode for an HDMI connector.

## Control flow
Connector initialization/reset calls the reset helper. Atomic check invokes the HDMI connector check helper to validate state. Commit/hotplug paths update or clear audio and general HDMI infoframes and refresh forced/hotplug state. Mode probing can call the HDMI mode-valid helper against a connector.

## Dependencies
The header forward declares DRM atomic state, connector, connector state, display mode, HDMI audio infoframe, connector status, and mode status types. Implementations depend on DRM atomic connector state and HDMI infoframe helpers.

## Integration points
HDMI bridge and encoder drivers use these helpers to align connector atomic state with HDMI metadata programming. Audio and hotplug helpers connect connector status to infoframe and audio-routing changes.

## Risks
State reset must allocate/initialize HDMI-specific connector state before atomic checks access it. Infoframe updates must be ordered with hardware enable and connector status. Mode validation depends on connector properties and sink capabilities being current.

## Test/build signals
Build signals include HDMI atomic drivers compiling against the prototypes. Runtime signals include successful atomic checks, correct infoframe updates across mode changes, audio infoframe clearing on disable, hotplug/force behavior, and accurate HDMI mode validation.
