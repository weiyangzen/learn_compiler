# Research: sources/linux/include/drm/drm_audio_component.h

## Purpose
This header defines the bidirectional component interface between DRM display drivers and HDA audio drivers for HDMI/DP audio. It lets audio code request display power, synchronize audio clocks/rates, query ELD data, and receive pin/ELD notifications from the display side.

## Important APIs/data structures
- `struct drm_audio_component_ops` is implemented by DRM drivers and called by HDA code. It includes power well get/put, codec wake override, CDCLK query, audio rate synchronization, and ELD retrieval.
- `struct drm_audio_component_audio_ops` is implemented by HDA code and called by DRM. It includes pin ELD notification, pin-to-port conversion, and optional master bind/unbind hooks.
- `struct drm_audio_component` stores the DRM device pointer, both ops tables, and `master_bind_complete`.

## Control flow
During component binding, DRM and audio drivers exchange ops tables and signal completion once the master bind is ready. Audio setup can acquire display audio power, program sample-rate derived N/CTS values through DRM, and fetch ELD bytes for a port/pipe. DRM hotplug or pipeline changes notify the HDA side through `pin_eld_notify()`.

## Dependencies
The header includes kernel completion and type definitions and forward declares `struct device`. It depends on the Linux component model and on DRM/HDA implementations that understand port, pipe, pin, ELD, and display power-well semantics.

## Integration points
This is used by integrated GPU display drivers and HDA codec drivers that need direct coordination for HDMI/DP audio. It complements connector ELD fields in `drm_connector.h` and bridge/connector HDMI audio support in the broader DRM stack.

## Risks
Power-well cookies must be paired correctly between `get_power()` and `put_power()`. ELD size reporting can exceed the copied buffer length, so callers must respect the returned original length and maximum copy size. Binding order and dynamic unbind paths can race with audio callbacks unless the component lifetime is controlled carefully.

## Test/build signals
Compile coverage appears in DRM drivers with HDA component support. Runtime signals include HDMI/DP audio enumeration, ELD updates on hotplug, power management transitions, sample-rate changes, and component bind/unbind tests.
