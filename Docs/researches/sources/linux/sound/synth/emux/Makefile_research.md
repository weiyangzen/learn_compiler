# Research: sources/linux/sound/synth/emux/Makefile

## Purpose
Defines the ALSA EMUX wavetable synth module composition, including core synth logic, sequencer support, soundfont handling, optional proc reporting, and optional OSS sequencer compatibility.

## Important APIs/data structures
- `snd-emux-synth-y` includes `emux.o`, `emux_synth.o`, `emux_seq.o`, `emux_nrpn.o`, `emux_effect.o`, `emux_hwdep.o`, and `soundfont.o`.
- `snd-emux-synth-$(CONFIG_SND_PROC_FS) += emux_proc.o` conditionally adds proc support.
- `CONFIG_SND_SEQUENCER_OSS` conditionally adds `emux_oss.o`.
- `obj-$(CONFIG_SND_SYNTH_EMUX) += snd-emux-synth.o` links the module/library.

## Control flow
- The object set is selected at build time based on procfs and OSS sequencer compatibility options.

## Dependencies
- Requires the EMUX source files listed above and `soundfont.o` from the same directory.
- Depends on top-level recursion from `sources/linux/sound/synth/Makefile`.

## Integration points
- Provides the compiled implementation behind the exported `snd_emux_*` APIs used by hardware wavetable drivers.
- Optional objects correspond to conditional prototypes in `emux_voice.h`.

## Risks
- If `CONFIG_SND_PROC_FS` or `CONFIG_SND_SEQUENCER_OSS` changes, available runtime interfaces change without source changes.
- `soundfont.o` is part of this module even though it is outside this work item; EMUX reports should treat it as an external dependency.

## Test/build signals
- `CONFIG_SND_SYNTH_EMUX=m` should produce `snd-emux-synth.ko`.
- Build variants should be checked with procfs and OSS sequencer options both enabled and disabled.
