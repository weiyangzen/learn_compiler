# Research: sources/linux/include/uapi/sound/sfnt_info.h

## Purpose
This header defines the ALSA Emux/wavetable SoundFont patch ABI, retaining compatibility with OSS AWE patch records while exposing hwdep ioctls for sample and preset management.

## Important APIs/Data Structures
Core records include `soundfont_patch_info`, `soundfont_open_parm`, `soundfont_voice_parm`, `soundfont_voice_info`, `soundfont_voice_rec_hdr`, `soundfont_sample_info`, `soundfont_voice_map`, and `snd_emux_misc_mode`. Ioctls include version query, patch load, sample reset/removal, memory query, and miscellaneous mode control.

## Control Flow
Userspace sends patch records through `SNDRV_EMUX_IOCTL_LOAD_PATCH`. The `type` field selects operations such as opening a patch, loading voice info, loading sample data, replacing data, mapping presets, probing data, or removing info.

## Dependencies
It includes `<sound/asound.h>` and depends on ALSA UAPI types, endian configuration for `SNDRV_OSS_PATCHKEY`, and ioctl macros.

## Integration Points
It connects sequencer/wavetable userspace loaders to the Emux synth driver and legacy AWE-compatible patch tooling.

## Risks
The ABI carries variable data after fixed headers, so length validation is critical. Endian-dependent patch keys and legacy struct layouts must remain stable.

## Test/Build Signals
Build coverage comes from ALSA UAPI consumers. Runtime signals include successful SoundFont loading, correct memory accounting, and expected preset/sample behavior in the Emux synth.
