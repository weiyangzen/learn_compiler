# Research: sources/linux/include/sound/hda_component.h

## Purpose
This header declares the HDA audio-component bridge used to coordinate HDA audio drivers with DRM display audio support. It provides display power, codec wake, audio-rate synchronization, ELD retrieval, and notifier registration APIs for GPU/display audio integration.

## Important APIs/Data Structures
The public functions are `snd_hdac_set_codec_wakeup`, `snd_hdac_display_power`, `snd_hdac_sync_audio_rate`, `snd_hdac_acomp_get_eld`, `snd_hdac_acomp_init`, `snd_hdac_acomp_exit`, and `snd_hdac_acomp_register_notifier`. `HDA_CODEC_IDX_CONTROLLER` reserves an audio-component index for the controller beyond normal codec indices.

## Control Flow
When component support is enabled, an HDA bus initializes the component with DRM audio callbacks and a master-match function. During HDMI/DP operation the audio side toggles display power, requests ELD bytes, synchronizes audio rates, and registers notifiers for display changes. When component support is disabled, inline stubs return `-ENODEV` or no-op so callers can compile without the DRM bridge.

## Dependencies
The header includes `drm/drm_audio_component.h` and `sound/hdaudio.h`. Its real implementation is controlled by `CONFIG_SND_HDA_COMPONENT`; otherwise the local static inline fallbacks are used.

## Integration Points
HDA HDMI codec paths use this bridge to talk to display/GPU drivers. It sits between `struct hdac_bus`/`struct hdac_device` and DRM audio-component operations, especially for ELD and connector power state.

## Risks
The API is optional at compile time, so callers must handle `-ENODEV`. Display-power reference mismatches can affect HDMI/DP availability or power consumption. ELD buffers require correct max-byte handling, and notifier callbacks can race display hotplug or codec teardown if lifetimes are not coordinated.

## Test/Build Signals
Build signals are successful compilation with and without `CONFIG_SND_HDA_COMPONENT`. Runtime signals include HDMI/DP audio hotplug, ELD read success, display power transitions, and absence of probe failures when DRM component support is unavailable.
