# Research: sources/linux/sound/core/oss/pcm_plugin.c

## Purpose
`pcm_plugin.c` provides the shared OSS PCM plugin pipeline used when OSS-visible audio parameters differ from the ALSA hardware parameters. It allocates plugin buffers, computes frame-count conversions through a chain, chooses compatible slave formats, builds format/rate/channel/copy plugin chains, transfers playback/capture samples through those chains, and supplies area copy/silence helpers.

## Important APIs and Data Structures
- `snd_pcm_plugin_build()` allocates and initializes a `struct snd_pcm_plugin`, including format descriptors, widths, channel descriptors, and optional extra data.
- `snd_pcm_plug_alloc()` allocates intermediate plugin buffers sized for the current OSS period.
- `snd_pcm_plug_client_size()` and `snd_pcm_plug_slave_size()` translate frame counts between OSS client and ALSA slave domains.
- `snd_pcm_plug_slave_format()` chooses the closest hardware-supported format for a requested OSS format.
- `snd_pcm_plug_format_plugins()` constructs the conversion chain with mulaw, route, rate, linear, and copy plugins as needed.
- `snd_pcm_plug_write_transfer()` and `snd_pcm_plug_read_transfer()` execute the chain.
- `snd_pcm_area_silence()` and `snd_pcm_area_copy()` operate on `snd_pcm_channel_area` descriptors.

## Control Flow
For playback, the chain starts with client channels and moves forward through `plugin_first` to `plugin_last`; each plugin writes into the next plugin's client channels unless it is the final I/O plugin. For capture, `snd_pcm_plug_read_transfer()` first estimates the required source frames, then walks forward from the first plugin and finishes in caller-provided destination channels.

`snd_pcm_plug_format_plugins()` determines source and destination formats from client and slave hw params. It may linearize mu-law before resampling, reduce channels before rate conversion, convert to signed 16-bit for the simple rate converter, apply final format conversion, expand channels, and add a copy plugin for interleaved/non-interleaved access changes.

Frame conversion uses each plugin's `src_frames` and `dst_frames` callbacks. With `check_size` enabled, calculations also clamp to allocated intermediate buffers to avoid overrunning plugin storage.

## Dependencies
- Depends on `pcm_plugin.h` for the plugin contract and on builder functions implemented in neighboring OSS plugin files.
- Uses ALSA format helpers such as `snd_pcm_format_physical_width()`, `snd_pcm_format_linear()`, endian/sign queries, and `snd_pcm_format_set_silence()`.
- Uses kernel allocation helpers `kzalloc`, `kvzalloc`, and `kvfree`.

## Integration Points
- Called from `pcm_oss.c` during OSS parameter setup and read/write transfer.
- Plugin nodes are linked through `runtime->oss.plugin_first` and `plugin_last`, which are managed by `pcm_oss.c`.
- `snd_pcm_area_copy()` and `snd_pcm_area_silence()` are reused by route/rate/copy-style plugins.
- It relies on plugin-specific builders such as `snd_pcm_plugin_build_rate()` and `snd_pcm_plugin_build_route()`.

## Risks
- The conversion chain order is semantically important; changing it can alter channel mapping, sample format, or resampling assumptions.
- Buffer allocation rejects periods over 1 MiB and non-byte-aligned widths; callers must handle those failures during parameter negotiation.
- `snd_pcm_plug_slave_format()` uses a heuristic "badness" score, so new formats require care to avoid poor fallback choices.
- Area copy/silence includes special 4-bit IMA ADPCM handling and notes unresolved sub-byte offset limitations.

## Test and Build Signals
- Requires `CONFIG_SND_PCM_OSS_PLUGINS`; without it the header provides identity size helpers and no chain.
- Build should cover plugin builders for linear, mu-law, rate, route, copy, and I/O.
- Runtime validation should cover playback and capture with mismatched rates, formats, channel counts, and interleaving modes.
