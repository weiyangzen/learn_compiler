# Research: sources/linux/sound/pci/emu10k1/emu10k1_synth_local.h

## Purpose
This local header declares the internal interface shared by the EMU10K1 wavetable synth source files. It ties synth registration, callback operations, sample loading, and voice stealing together.

## Important APIs/Data Structures
The declared functions are `snd_emu10k1_sample_new()`, `snd_emu10k1_sample_free()`, `snd_emu10k1_memhdr_init()`, `snd_emu10k1_ops_setup()`, and `snd_emu10k1_synth_get_voice()`. It includes `<sound/core.h>` and `<sound/emu10k1_synth.h>`, bringing in `struct snd_emux`, `struct snd_sf_sample`, `struct snd_util_memhdr`, and `struct snd_emu10k1`.

## Control Flow
There is no runtime control flow in the header. It provides prototypes so `emu10k1_synth.c` can install operations from `emu10k1_callback.c`, and the callback file can reference sample allocation functions from `emu10k1_patch.c`.

## Dependencies
This header depends on Linux time definitions and ALSA EMU10K1 synth declarations. The prototype `snd_emu10k1_memhdr_init()` is declared here even though its implementation is not among the listed files, so linkage depends on other module objects.

## Integration Points
It is included by `emu10k1_synth.c`, `emu10k1_callback.c`, and `emu10k1_patch.c`. The Makefile links those three files into `snd-emu10k1-synth`.

## Risks
Prototype drift between this header and implementation files would break the synth module build. Because it is local to the synth module, adding public dependencies here can unnecessarily couple synth internals to unrelated driver code.

## Test/Build Signals
The direct signal is successful compilation and linking of `snd-emu10k1-synth`. Runtime signals are indirect: synth probe, callback setup, sample load/free, and voice stealing must all resolve through these declarations.
