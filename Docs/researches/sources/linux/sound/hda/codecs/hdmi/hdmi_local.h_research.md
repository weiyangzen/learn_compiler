# Research: sources/linux/sound/hda/codecs/hdmi/hdmi_local.h

## Purpose
Defines the private data structures, constants, operation hooks, and exported function prototypes shared by HDMI/DisplayPort HD-audio codec implementations.

## Important APIs/Data Structures
- `struct hdmi_spec_per_cvt` tracks converter NID, assignment state, silent-stream state, and PCM capability limits.
- `struct hdmi_spec_per_pin` tracks virtual pin state, MST device id, mux list, ELD, work item, PCM attachment, current stream/channel state, non-PCM state, and channel-map override.
- `struct hdmi_ops` is the vendor override table for ELD read, infoframe setup, HBR setup, stream setup, converter fixup, and silent-stream control.
- `struct hdmi_spec` is the main codec-private state: converter/pin arrays, PCM records, locks, mapping bitmaps, DRM audio component data, channel-map ops, vendor metadata, and silent-stream configuration.
- `struct hdmi_audio_infoframe`, `struct dp_audio_infoframe`, and `union audio_infoframe` model the HDMI/DP audio infoframe payloads written by `hdmi.c`.
- `SUPPORTED_RATES`, `SUPPORTED_MAXBPS`, and `SUPPORTED_FORMATS` define shared safe or full PCM capability masks depending on `LIMITED_RATE_FMT_SUPPORT`.

## Control Flow
There is no runtime control flow in the header. It shapes the control flow by declaring generic HDMI entry points, audio-component callbacks, and simple/legacy HDMI entry points that the C files call through codec ops and exported symbols.

## Dependencies
- Includes ALSA core, jack, HDA audio, i915/audio-component, channel-map, and HDA codec headers plus local HDA helpers.
- `codec_has_acomp()` depends on `CONFIG_SND_HDA_COMPONENT`; without it, the macro always reports false.
- The `get_pin()`, `get_cvt()`, `get_hdmi_pcm()`, and `get_pcm_rec()` macros depend on `snd_array` layout inside `struct hdmi_spec`.

## Integration Points
- Used by all files in `sources/linux/sound/hda/codecs/hdmi/`.
- Exposes generic helpers for vendor modules through the `SND_HDA_CODEC_HDMI` namespace.
- Bridges ALSA HDA codec state with DRM audio component notification by storing `drm_audio_ops`, `port2pin`, and notifier state in `struct hdmi_spec`.

## Risks
- Array-backed helpers do not perform bounds checks; callers must validate pin, converter, and PCM indexes.
- `pcm_rec` is fixed at eight entries, so generic build code must keep PCM creation bounded.
- Vendor overrides in `struct hdmi_ops` are optional; callers must either initialize default ops or guard optional entries.
- MST virtual pin semantics rely on consistent `pin_nid`, `dev_id`, and `pin_nid_idx` handling across all users.

## Test/Build Signals
- Build signal: every HDMI codec object using this header should compile against the shared structure definitions and exported prototypes.
- Namespace signal: external users link against symbols exported from `hdmi.c` and `simplehdmi.c` under `SND_HDA_CODEC_HDMI`.
- Runtime signal: channel-map, ELD, hotplug, converter assignment, and audio-component paths all share the same `struct hdmi_spec` layout without corruption.
