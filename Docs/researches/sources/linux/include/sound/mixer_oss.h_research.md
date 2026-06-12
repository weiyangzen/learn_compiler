# Research: sources/linux/include/sound/mixer_oss.h

## Purpose
This header defines the OSS mixer compatibility layer structures used by ALSA when OSS mixer emulation is enabled.

## Important APIs/Data Structures
`SNDRV_OSS_MAX_MIXERS` limits slots to 32. `struct snd_mixer_oss_slot` describes one OSS mixer channel with stereo flag, get/put volume callbacks, get/put recording-source callbacks, private data, free hook, and cached volume. `struct snd_mixer_oss` stores card, id/name, slots, exclusive recording-source mask, global recsrc callbacks, mutex, proc entry, OSS device allocation state, and current recsrc. `struct snd_mixer_oss_file` binds an open file to card and mixer. `snd_mixer_oss_ioctl_card` dispatches OSS mixer ioctls.

## Control Flow
When OSS mixer emulation is enabled, ALSA maps OSS mixer ioctls to slots backed by ALSA controls or driver callbacks. Opens create a mixer file context, ioctls get/set volume or recording source, and proc state may expose compatibility information.

## Dependencies
All declarations are gated by `CONFIG_SND_MIXER_OSS`. The header relies on ALSA card/info and Linux mutex types from includers.

## Integration Points
ALSA control and card layers use this header to support legacy `/dev/mixer` applications. It connects OSS numeric mixer channels to ALSA mixer controls.

## Risks
OSS semantics do not map perfectly to ALSA controls, especially exclusive recording source selection and stereo volume scaling. Since the whole interface is config-gated, callers must not reference its types when emulation is disabled.

## Test/Build Signals
Build signals are OSS mixer emulation enabled. Runtime signals include legacy mixer ioctl compatibility, correct volume and recsrc mapping, proc entry consistency, and no regressions in native ALSA controls.
