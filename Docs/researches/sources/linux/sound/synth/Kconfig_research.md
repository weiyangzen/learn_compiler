# Research: sources/linux/sound/synth/Kconfig

## Purpose
Declares the hidden `SND_SYNTH_EMUX` tristate symbol used to build the ALSA EMU wavetable synthesizer support library.

## Important APIs/data structures
- `config SND_SYNTH_EMUX` is a bare tristate with no prompt, dependencies, or help text in this file.

## Control flow
- The symbol is selected or depended on by other sound drivers outside this listed subset; this file itself only declares it.

## Dependencies
- No direct dependencies are expressed here.

## Integration points
- `sources/linux/sound/synth/emux/Makefile` builds `snd-emux-synth.o` when `CONFIG_SND_SYNTH_EMUX` is enabled.

## Risks
- Because the symbol is hidden here, build enablement is indirect and depends on other Kconfig files selecting it correctly.

## Test/build signals
- Setting `CONFIG_SND_SYNTH_EMUX=m/y` should cause the EMUX synth object to build through the synth Makefiles.
