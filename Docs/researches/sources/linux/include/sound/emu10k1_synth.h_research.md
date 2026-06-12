# Research: sources/linux/include/sound/emu10k1_synth.h

## Purpose
This header defines the sequencer-device contract for the EMU10K1 wavetable synth integration. It bridges the EMU10K1 hardware driver to the generic Emux synthesizer layer.

## Important APIs/Data Structures
`SNDRV_SEQ_DEV_ID_EMU10K1_SYNTH` names the sequencer device as `emu10k1-synth`. `struct snd_emu10k1_synth_arg` passes the EMU10K1 hardware pointer, sequencer client index, number of sequencer ports, and maximum voices. `EMU10K1_MAX_MEMSIZE` caps synth sample memory at 32 MB.

## Control Flow
There is no executable flow. The expected setup flow is that the EMU10K1 driver creates a sequencer device using this ID and argument struct, then the synth module registers Emux ports and voices using the supplied hardware state.

## Dependencies
The header includes `<sound/emu10k1.h>` and `<sound/emux_synth.h>`, so it depends on the full EMU10K1 hardware state and generic Emux abstractions.

## Integration Points
EMU10K1 card initialization uses this header when registering the wavetable synth. The synth layer uses `hwptr` to allocate voices and sample memory on the EMU10K1 hardware while exposing ALSA sequencer ports.

## Risks
The struct is a module boundary contract; changing field order or semantics can break synth registration. The maximum memory constant must remain consistent with EMU10K1 hardware addressing and sample memory allocation.

## Test/Build Signals
Build signal is successful compilation of EMU10K1 synth support. Runtime signals include creation of the `emu10k1-synth` sequencer device, expected number of ports, successful SoundFont/sample memory allocation within the cap, and MIDI wavetable playback using hardware voices.
