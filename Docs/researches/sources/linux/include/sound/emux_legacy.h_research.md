# Research: sources/linux/include/sound/emux_legacy.h

## Purpose
This header preserves OSS-compatible control and effect definitions for Emu8000/Emux synthesizer devices. It maps legacy OSS commands, mode IDs, and effect parameter indexes onto ALSA Emux behavior.

## Important APIs/Data Structures
Macros define OSS hardware control command numbers such as `_EMUX_OSS_REVERB_MODE`, `_EMUX_OSS_CHORUS_MODE`, `_EMUX_OSS_INITIALIZE_CHIP`, and `_EMUX_OSS_EQUALIZER`, plus mode flags and masks. The first enum defines Emux mode controls such as version, pan, GUS bank, default preset/bank/drum, chorus/reverb, bass/treble, and debug. The second enum defines effect slots for envelopes, LFOs, pitch, chorus, reverb, cutoff, filter Q, sample and loop offsets, and attenuation. `EMUX_NUM_EFFECTS` and effect flag values define table sizing and semantics.

## Control Flow
There is no executable flow. Legacy OSS ioctl or event handling code interprets incoming command IDs, indexes the mode or effect enums, and updates Emux port/voice state accordingly.

## Dependencies
The header includes `<sound/seq_oss_legacy.h>` and depends on OSS sequencer compatibility being enabled where these definitions are used.

## Integration Points
`emux_synth.h` includes this header for mode and effect table sizes. OSS compatibility paths use the constants to translate old AWE/Emux controls into modern ALSA sequencer and SoundFont voice parameters.

## Risks
The numeric values are ABI-like compatibility constants; changing them would break old user-space tools. Some modes are obsolete or unsupported, so implementation code must gracefully ignore or emulate them without corrupting modern Emux state.

## Test/Build Signals
Build signal is successful Emux and OSS sequencer compatibility compilation. Runtime signals include legacy OSS synth controls changing expected Emux parameters, old SoundFont/effect tools functioning, and unsupported commands failing predictably.
