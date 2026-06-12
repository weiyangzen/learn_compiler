# Research: sources/linux/sound/core/oss/pcm_plugin.h

## Purpose
`pcm_plugin.h` defines the OSS PCM plugin interface used by the ALSA OSS compatibility layer. It provides the common channel-area model, plugin format descriptors, plugin callback table, builder prototypes, transfer helpers, and fallback inline behavior when OSS plugins are disabled.

## Important APIs and Data Structures
- `enum snd_pcm_plugin_action` defines lifecycle actions `INIT` and `PREPARE`.
- `struct snd_pcm_channel_area` describes channel memory with bit offsets and bit steps.
- `struct snd_pcm_plugin_channel` wraps an area with frame count and `enabled`/`wanted` flags.
- `struct snd_pcm_plugin_format` holds format, rate, and channel count.
- `struct snd_pcm_plugin` is the core node: it stores source/destination formats, access mode, frame mapping callbacks, channel callback, transfer callback, action callback, list links, parent substream, private data, intermediate buffer, and flexible `extra_data`.
- Prototypes cover plugin construction, freeing, chain allocation, frame-size conversion, slave-format selection, chain creation, read/write transfer, and area copy/silence.

## Control Flow
The header encodes a pipeline contract. Builders allocate a plugin node and fill in callbacks. `pcm_oss.c` links nodes in `runtime->oss`, then `pcm_plugin.c` walks the list for playback/capture transfer. Callers ask for channel descriptors with `client_channels`, invoke `transfer`, and use `src_frames`/`dst_frames` to map frame counts between adjacent stages.

When `CONFIG_SND_PCM_OSS_PLUGINS` is disabled, client/slave size conversions collapse to identity and slave format selection returns the requested format. The OSS direct path can still compile without plugin conversion support.

## Dependencies
- Requires ALSA PCM core types such as `snd_pcm_substream`, `snd_pcm_uframes_t`, `snd_pcm_sframes_t`, `snd_pcm_format_t`, and `snd_pcm_access_t`.
- The plugin-enabled portion is guarded by `CONFIG_SND_PCM_OSS_PLUGINS`.
- Area helpers depend on ALSA sample-format semantics implemented elsewhere.

## Integration Points
- Included by `pcm_oss.c`, `pcm_plugin.c`, and individual plugin implementations such as rate and route converters.
- Exposes OSS read/write transfer symbols used by the final I/O plugin and by the compatibility layer.
- The `FULL` and `HALF` macros tie route-style gain constants to `ROUTE_PLUGIN_RESOLUTION`.

## Risks
- Callback signatures are the ABI between plugin builders and the chain executor; mismatched source/destination assumptions can corrupt audio.
- `snd_pcm_channel_area` uses bit offsets, but not all implementations fully support sub-byte layouts.
- The disabled-plugin inline fallbacks intentionally hide conversion support; callers must not assume non-identity conversion exists unless the config is enabled.

## Test and Build Signals
- Build with and without `CONFIG_SND_PCM_OSS_PLUGINS` to check both the full interface and inline fallback paths.
- Compile all plugin implementation files together to validate prototype agreement.
- Runtime plugin-chain tests should verify correct `enabled`/`wanted` channel propagation and frame-count conversion.
