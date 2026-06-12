# Research: sources/linux/sound/core/oss/route.c

## Purpose
`route.c` implements the OSS PCM channel routing plugin. It performs simple channel-count conversion for matching sample format and rate: mono is expanded to every destination channel, matching channel positions are copied, and extra destination channels are silenced.

## Important APIs and Data Structures
- `zero_areas()` silences wanted destination channels and marks them disabled.
- `copy_area()` copies one source channel to one destination channel and marks it enabled.
- `route_transfer()` is the plugin transfer callback.
- `snd_pcm_plugin_build_route()` validates rate/format compatibility and creates a route conversion plugin.

## Control Flow
The builder rejects mismatched rates or sample formats, then allocates a plugin named "route conversion" with no extra private data and installs `route_transfer`.

Transfer clamps `frames` to the first destination channel's capacity. If the source has one channel, that source is copied to all destination channels. Otherwise it copies channels one-to-one while both source and destination channels exist, then silences remaining destination channels if the destination count is larger than the source count.

## Dependencies
- Depends on `pcm_plugin.h` for plugin contracts.
- Uses `snd_pcm_area_copy()` and `snd_pcm_area_silence()` from `pcm_plugin.c`.
- Assumes source and destination sample format are identical.

## Integration Points
- Built by `snd_pcm_plug_format_plugins()` for channel reduction before rate conversion and channel extension after format/rate conversion.
- Used in OSS playback and capture plugin chains managed by `pcm_oss.c`.
- Its behavior is intentionally simpler than arbitrary matrix routing; it relies on channel order conventions from the surrounding ALSA/OSS path.

## Risks
- Multi-channel reduction simply drops channels beyond the destination count; it does not mix down.
- Mono expansion duplicates the same source to all destinations, which may not match spatial layout expectations for every device.
- Extra destination channels are only silenced when they are marked wanted.
- Frame clamping uses `dst_channels[0].frames`, assuming all destination channels have compatible capacity.

## Test and Build Signals
- Build requires OSS plugin support and `pcm_plugin.c`.
- Test mono-to-stereo, stereo-to-mono, multi-channel truncation, and destination expansion with wanted/unwanted channels.
- Validate that no format or rate conversion is attempted by this plugin; those must be handled by other chain stages.
