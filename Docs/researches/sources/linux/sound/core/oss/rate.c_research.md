# Research: sources/linux/sound/core/oss/rate.c

## Purpose
`rate.c` implements the basic OSS PCM sample-rate conversion plugin. It converts signed 16-bit PCM between different rates using simple linear interpolation/decimation and maintains per-channel history so consecutive transfers remain continuous.

## Important APIs and Data Structures
- `struct rate_channel` stores the last two signed 16-bit samples for one channel.
- `struct rate_priv` stores fixed-point `pitch`, current fractional `pos`, selected converter function, cached frame-count mappings, and a flexible array of channel history.
- `resample_expand()` handles source rates below destination rates.
- `resample_shrink()` handles source rates above destination rates.
- `rate_src_frames()` and `rate_dst_frames()` translate frame counts with cached power-of-two scaling shortcuts.
- `snd_pcm_plugin_build_rate()` validates formats, allocates plugin private data, computes pitch, and installs callbacks.

## Control Flow
The builder requires equal channel counts, signed 16-bit source and destination formats, and different rates. It chooses expand or shrink mode based on rate ordering, initializes state, and attaches `transfer`, `src_frames`, `dst_frames`, and `action` callbacks.

During transfer, the plugin computes destination frames from input frames, clamps to the destination channel buffer capacity, and calls the selected converter. Each channel walks its source and destination areas using area bit offsets and steps converted to 16-bit sample strides. Disabled source channels produce silence if the destination channel is wanted.

Lifecycle actions `INIT` and `PREPARE` reset the fractional position and per-channel sample history.

## Dependencies
- Depends on `pcm_plugin.h` for plugin structures and builder API.
- Uses `snd_pcm_area_silence()` from `pcm_plugin.c`.
- Uses ALSA/kernel helpers such as `snd_BUG_ON()` and `DIV_ROUND_CLOSEST()`.

## Integration Points
- Built by `snd_pcm_plug_format_plugins()` when source and destination rates differ by more than the OSS plugin rate-match tolerance.
- Usually receives signed 16-bit PCM because `pcm_plugin.c` inserts a linear conversion before rate conversion when needed.
- Participates in OSS read/write chains through the generic plugin transfer functions.

## Risks
- The converter is intentionally simple and not high-fidelity; it uses linear interpolation and coarse fixed-point arithmetic (`SHIFT` 11).
- Only signed 16-bit PCM is supported; builder checks catch mismatched formats.
- `data->pos` is shared across channels after each loop, so assumptions about synchronous channel processing are important.
- Area alignment checks are under `CONFIG_SND_DEBUG`; non-debug builds rely on callers to provide sane channel areas.

## Test and Build Signals
- Requires `CONFIG_SND_PCM_OSS_PLUGINS` and builds as part of OSS plugin support.
- Exercise upsampling and downsampling, mono and multi-channel streams, repeated small transfers, and prepare/recover paths.
- Verify that disabled channels are silenced and that frame counts are clamped to allocated destination buffers.
