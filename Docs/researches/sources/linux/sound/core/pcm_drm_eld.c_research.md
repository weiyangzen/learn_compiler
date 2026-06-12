# Research: sources/linux/sound/core/pcm_drm_eld.c

## Purpose
`pcm_drm_eld.c` provides ALSA helpers for HDMI/DisplayPort ELD data. It constrains PCM runtime rates and channels according to DRM ELD short audio descriptors, parses raw ELD into `snd_parsed_hdmi_eld`, and prints parsed ELD information for debug and procfs reporting.

## Important APIs and Data Structures
- `eld_rates[]` lists the rate table used by ELD hardware rules.
- `sad_rate_mask()` and `sad_max_channels()` interpret one short audio descriptor by coding type.
- `eld_limit_rates()` and `eld_limit_channels()` are ALSA hw-rule callbacks.
- `snd_pcm_hw_constraint_eld()` installs rate and channel constraints into a PCM runtime.
- `hdmi_update_short_audio_desc()` fills `struct snd_cea_sad` from a three-byte SAD.
- `snd_parse_eld()` parses raw ELD into `struct snd_parsed_hdmi_eld`.
- `snd_show_eld()` and `snd_print_eld_info()` emit debug/procfs-readable information.

## Control Flow
Constraint setup adds two dependent rules: rate depends on channels and channels depends on rate. Rate limiting scans SADs that can satisfy the requested channel interval and builds a rate mask. Channel limiting converts the requested rate interval to a mask and raises the maximum allowed channels for SADs matching those rates.

ELD parsing clears the output structure, validates the ELD version, reads baseline fields, checks monitor-name length and SAD bounds against the provided buffer size, parses each SAD, and applies a permissive speaker-allocation fallback when SADs exist but speaker allocation is absent.

## Dependencies
- DRM ELD helpers from `<drm/drm_edid.h>` and `<drm/drm_eld.h>`.
- HDMI coding constants from `<linux/hdmi.h>`.
- ALSA PCM constraints and info buffer APIs.
- Unaligned little-endian access helpers for ELD IDs.

## Integration Points
- HDMI/DisplayPort audio drivers call `snd_pcm_hw_constraint_eld()` after obtaining sink ELD data.
- Drivers can call `snd_parse_eld()` and `snd_show_eld()` for device debug.
- Procfs output uses `snd_print_eld_info()` when `CONFIG_SND_PROC_FS` is enabled.

## Risks
- Raw ELD can be malformed; parser size checks guard monitor name and SAD ranges but callers must provide a valid buffer pointer and size.
- Compressed formats map rate families differently from LPCM; unsupported compressed formats fall back to raw SAD rate bits with TODO comments.
- Default `rate_mask = 7` permits base 32/44.1/48 kHz rates even when no SAD is found.
- Constraint behavior depends on interval min/max only, not every discrete rate inside the interval.

## Test and Build Signals
- Build needs DRM ELD headers and ALSA PCM; procfs printer needs `CONFIG_SND_PROC_FS`.
- Test ELDs with LPCM, AC3/DTS, EAC3/DTS-HD/MLP, malformed monitor lengths, truncated SAD arrays, missing speaker allocation, and partial ELD versions.
- Runtime validation should inspect negotiated PCM rates/channels against real HDMI sink capabilities.
