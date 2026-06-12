# Research: sources/linux/drivers/gpu/drm/display/drm_hdmi_audio_helper.c

## Purpose

This file adapts DRM HDMI connector audio callbacks to the generic ALSA HDMI codec platform device interface. It lets DRM HDMI drivers register connector-backed codec operations, publish ELD data, handle DAI endpoint matching, and notify the codec when plug state changes.

## Important APIs/Data Structures

- `drm_connector_hdmi_audio_init()` registers an `HDMI_CODEC_DRV_NAME` platform device using `struct hdmi_codec_pdata`.
- `drm_connector_hdmi_audio_plugged_notify()` records and forwards connector plugged state to a registered codec callback.
- `struct drm_connector_hdmi_audio_funcs` is the driver-provided callback table for startup, prepare, shutdown, and optional mute-stream handling.
- `connector->hdmi_audio` stores the callback table, DAI port, codec platform device, plugged callback, callback device, lock, and last plug state.
- `drm_connector_hdmi_audio_ops` is the `struct hdmi_codec_ops` bridge passed to the ALSA HDMI codec.

## Control Flow

- Initialization validates that required DRM driver callbacks exist, stores the callback table and DAI port on the connector, and registers a platform device with connector data attached.
- ALSA codec startup, prepare, shutdown, and mute hooks enter local wrapper functions and then call the corresponding DRM connector callbacks.
- `get_eld` takes `connector->eld_mutex`, copies the connector ELD into the caller buffer with length clamping, and releases the mutex.
- `get_dai_id` rejects disabled DAI ports, parses the OF endpoint, and returns DAI ID 0 when the endpoint port matches `connector->hdmi_audio.dai_port`.
- `hook_plugged_cb` stores the codec callback under `hdmi_audio.lock` and immediately replays the last known plug state when a callback is registered.
- `drm_connector_hdmi_audio_plugged_notify()` updates `last_state` and invokes the stored callback if both function and callback device are present.

## Dependencies

- ALSA SoC HDMI codec definitions come from `<sound/hdmi-codec.h>`.
- Device-tree endpoint parsing uses `<linux/of_graph.h>`.
- Platform device registration uses `<linux/platform_device.h>`.
- DRM connector/device state comes from `<drm/drm_connector.h>` and `<drm/drm_device.h>`.
- Concurrency relies on `connector->eld_mutex` and `connector->hdmi_audio.lock`.

## Integration Points

- HDMI connector drivers call `drm_connector_hdmi_audio_init()` during connector setup, usually after initializing connector HDMI audio storage and locks.
- Driver-specific audio programming is implemented behind `struct drm_connector_hdmi_audio_funcs`, while ALSA invokes this helper through the HDMI codec framework.
- HDMI hotplug state from `drm_hdmi_state_helper.c` calls `drm_connector_hdmi_audio_plugged_notify()` to inform the codec about connect/disconnect transitions.
- ELD data is maintained by DRM EDID handling and read by the audio codec through this helper.

## Risks

- `prepare` and `shutdown` are mandatory; omitting either makes initialization fail with `-EINVAL`.
- The registered platform device is stored on the connector but this helper does not show teardown in this file, so driver lifetime management must account for the codec device.
- Plug callbacks are invoked under `hdmi_audio.lock`; callback implementations must avoid lock inversions or slow paths that assume the same lock.
- `get_dai_id` only returns ID 0 for the matching OF port, which fits simple connector codec mappings but may need driver-side handling for more complex topologies.
- `mute_stream` returns `-ENOTSUPP` when the driver omits it, so codecs must tolerate unsupported mute control.

## Test/Build Signals

- Build signal: the file depends on HDMI codec and OF graph APIs, so relevant kernel config combinations must compile.
- Initialization signal: missing mandatory callbacks should return `-EINVAL`; valid callbacks should register a platform device and store it in `connector->hdmi_audio.codec_pdev`.
- Runtime signal: hotplug registration should immediately receive the last known state, and later `drm_connector_hdmi_audio_plugged_notify()` calls should update the codec callback.
- Audio signal: ALSA prepare/shutdown paths should reach the driver callbacks and ELD reads should match the connector's current EDID-derived ELD.
