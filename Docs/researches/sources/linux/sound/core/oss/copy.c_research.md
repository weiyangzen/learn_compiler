# Research: sources/linux/sound/core/oss/copy.c

## Purpose
This file implements the OSS PCM plugin that copies audio frames when source and destination formats are already identical. It is a pass-through channel copier with silence handling for disabled channels.

## Important APIs/Data Structures
The main builder is `snd_pcm_plugin_build_copy()`. The transfer callback is `copy_transfer()`, which operates on `struct snd_pcm_plugin_channel` arrays and uses the plugin's source/destination format metadata.

## Control Flow
The builder verifies that format, rate, and channel count match, checks physical sample width, allocates a plugin named `"copy"`, and assigns `copy_transfer`. During transfer, each channel is validated for byte-aligned area offsets/steps. Disabled source channels either silence wanted destination channels or mark destination disabled. Enabled channels are copied with `snd_pcm_area_copy()`.

## Dependencies
It depends on ALSA PCM plugin infrastructure, PCM area copy/silence helpers, and `pcm_plugin.h`.

## Integration Points
The OSS PCM plugin chain uses this plugin when no conversion is needed but data still must move between plugin channel areas.

## Risks
The implementation assumes byte-aligned channel areas and returns `-ENXIO` when alignment checks fail. It copies using the source format, so builder validation must continue to reject mismatched formats.

## Test/Build Signals
Build requires `CONFIG_SND_PCM_OSS_PLUGINS`. Runtime validation is OSS PCM playback/capture paths that negotiate identical source/destination formats and preserve samples while silencing disabled channels.
