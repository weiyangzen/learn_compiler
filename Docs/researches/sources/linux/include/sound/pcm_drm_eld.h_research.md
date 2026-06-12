# Research: sources/linux/include/sound/pcm_drm_eld.h

## Purpose
This header defines HDMI/DisplayPort ELD parsing data structures and helpers for constraining PCM playback to display-advertised audio capabilities.

## Important APIs/Data Structures
Enums define ELD versions, CEA audio coding types, and extended coding types. `struct snd_cea_sad` stores parsed Short Audio Descriptor fields. ELD size/name/SAD limits and LPCM bit masks are defined. `struct snd_parsed_hdmi_eld` stores parsed monitor name, manufacturer/product, port ID, HDCP/AI flags, connection type, sync delay, speaker allocation, and SAD array. APIs are `snd_pcm_hw_constraint_eld`, `snd_parse_eld`, `snd_show_eld`, and `snd_print_eld_info` when procfs is enabled.

## Control Flow
Display or HDA HDMI code obtains raw ELD bytes, parses them into `snd_parsed_hdmi_eld`, optionally prints diagnostic information, and applies runtime constraints so ALSA exposes formats/rates/channels supported by the connected sink.

## Dependencies
The header relies on PCM runtime, device, bit macro, and ALSA info-buffer types from includer context. Proc printing is gated by `CONFIG_SND_PROC_FS`.

## Integration Points
HDA HDMI codecs, ASoC HDMI codecs, and DRM/display audio bridges use this interface to translate EDID-like sink data into ALSA PCM constraints and diagnostics.

## Risks
ELD data can be partial, malformed, or stale after hotplug. SAD limits must be respected to avoid overruns. Applying constraints too early or too late can expose unsupported modes or reject valid modes after monitor changes.

## Test/Build Signals
Build signals are HDMI audio users and procfs combinations. Runtime signals include successful ELD parsing, correct monitor/SAD reporting, PCM constraints matching sink capabilities, and hotplug updates after display changes.
