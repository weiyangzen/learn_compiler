# Research: sources/linux/include/drm/display/drm_hdmi_audio_helper.h

## Purpose
This header declares helper functions for registering HDMI audio support on a DRM connector and notifying plug state to the HDMI codec/audio side.

## Important APIs/data structures
- `drm_connector_hdmi_audio_init()` initializes connector HDMI audio with codec device, connector audio callbacks, maximum I2S channel count, I2S format mask, SPDIF support, and sound DAI port.
- `drm_connector_hdmi_audio_plugged_notify()` notifies audio users of connector plug/unplug state.
- It forward declares `struct drm_connector`, `struct drm_connector_hdmi_audio_funcs`, and `struct device`.

## Control flow
During connector initialization, a driver calls `drm_connector_hdmi_audio_init()` with its codec device and audio capabilities. Hotplug paths call `drm_connector_hdmi_audio_plugged_notify()` so the audio subsystem can react to display connection changes.

## Dependencies
The header includes Linux types and depends on DRM connector HDMI audio callback definitions supplied elsewhere. It also integrates with Linux device and ASoC/HDMI codec concepts through the codec device and DAI port.

## Integration points
HDMI bridge/encoder drivers use this helper to bind DRM connector state to audio codec registration. Hotplug integration ensures audio routing and availability follow display connection state.

## Risks
Incorrect channel count, I2S format mask, SPDIF flag, or DAI port can expose unusable audio capabilities. Plug notification must match connector detection state or userspace/audio routing can become stale. The init helper return value must be checked.

## Test/build signals
Build signals include HDMI drivers compiling with the helper declaration. Runtime signals include HDMI audio device registration, correct channel/format exposure, plug/unplug notifications, and audio playback only when the connector is active.
