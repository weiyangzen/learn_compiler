# Research: sources/linux/include/sound/pcm_oss.h

## Purpose
This header defines ALSA PCM OSS compatibility state. It stores per-task setup, runtime conversion/fragment settings, file stream pointers, and per-stream OSS registration/proc metadata.

## Important APIs/Data Structures
`struct snd_pcm_oss_setup` describes task-specific OSS behavior and fragment settings. `struct snd_pcm_oss_runtime` stores requested OSS rate/format/channels, fragment and buffer sizes, mmap bytes, conversion buffer, plugin chain when enabled, locks, rw refcount, trigger/prepare flags, and previous hardware pointer period. `struct snd_pcm_oss_file`, `struct snd_pcm_oss_substream`, `struct snd_pcm_oss_stream`, and `struct snd_pcm_oss` hold file, substream, stream, and device registration state.

## Control Flow
When OSS PCM emulation is enabled, OSS open/ioctl/read/write/mmap operations translate legacy `/dev/dsp` semantics into ALSA PCM substream operations. Runtime fields track requested OSS parameters until translated to ALSA hw/sw params, and plugins may convert formats or layouts.

## Dependencies
This header is included by `pcm.h` only under `CONFIG_SND_PCM_OSS`. It relies on PCM, mutex, atomic, and info-entry types from the includer context.

## Integration Points
The native PCM layer embeds these structures in `snd_pcm_runtime`, `snd_pcm_substream`, `snd_pcm_str`, and `snd_pcm` when OSS support is built, allowing old OSS applications to use ALSA devices.

## Risks
OSS fragment, blocking, mmap, and pointer semantics differ from native ALSA. Plugin conversions can change buffer accounting. Runtime flags must be synchronized by `params_lock` and `rw_ref` to avoid concurrent read/write races.

## Test/Build Signals
Build signals are `CONFIG_SND_PCM_OSS` and optional plugin support. Runtime signals include legacy `/dev/dsp` playback/capture, ioctl compatibility, fragment sizing, mmap behavior, and no regressions in native PCM paths.
