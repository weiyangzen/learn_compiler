# Research: sources/linux/include/sound/emux_synth.h

## Purpose
This header defines the generic ALSA Emux wavetable synthesizer abstraction used by EMU8000 and EMU10K1 synth implementations. It models hardware operators, synthesizer instance state, sequencer ports, voices, update flags, raw effects, and exported lifecycle helpers.

## Important APIs/Data Structures
`struct snd_emux_operators` is the hardware callback table for voice allocation, prepare/trigger/release/update/terminate/free, reset, sample load/free/reset, effect load, sysex, OSS ioctl, and pitch shift. `struct snd_emux` stores card, voice/memory limits, operator table, hardware pointer, MIDI/seq/hwdep settings, SoundFont list, voice array, locks, ports, virtual MIDI devices, timer, memory header, proc and OSS state. `struct snd_emux_port` contains MIDI channel set, mode, attenuation, drum flags, controls, and effect table. `struct snd_emux_voice` tracks each hardware voice state, note/velocity, SoundFont zone, channel, port, hardware pointer, register image, and computed targets. Exported helpers create, register, free, terminate all, and lock/unlock voices.

## Control Flow
Runtime flow is callback-driven: create `snd_emux`, fill hardware limits and ops, register with ALSA sequencer, accept MIDI/SoundFont events, allocate a voice, prepare hardware registers, trigger playback, update parameters, release/terminate notes, and free resources. Timers handle pending note-offs.

## Dependencies
The header includes ALSA sequencer, seq-device, SoundFont, MIDI emulation, OSS, legacy Emux, and virtual MIDI headers. It depends on kernel locking and timer infrastructure through included ALSA headers and implementation files.

## Integration Points
Hardware-specific synth drivers embed or point back to `struct snd_emux` and implement `snd_emux_operators`. ALSA sequencer, virtual MIDI, OSS compatibility, SoundFont loading, hwdep, and proc interfaces all converge on these structures.

## Risks
This is a central cross-driver ABI inside the kernel; lock ordering around `voice_lock` and `register_mutex`, callback ownership, and voice state transitions must be consistent. Raw effect table size is tied to legacy constants, so off-by-one mistakes can corrupt per-port effect state.

## Test/Build Signals
Build signal is successful compilation of Emux, EMU8000, and EMU10K1 synth modules. Runtime signals include sequencer client/port registration, SoundFont load/unload, voice allocation under polyphony pressure, correct note-on/note-off/sustain behavior, effect updates, virtual MIDI operation, and clean teardown.
