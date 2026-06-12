# Research: sources/linux/include/sound/seq_midi_emul.h

## Purpose
This header defines a MIDI channel-state emulator for ALSA sequencer clients whose hardware or software backend does not directly maintain full MIDI state.

## Important APIs and Data Structures
`struct snd_midi_channel` stores per-channel program, pressure, pitch bend, controller, note, RPN/NRPN, drum-channel, and mode state. `struct snd_midi_channel_set` groups channels for a client/port and tracks global MIDI mode and GS effects/master volume. `struct snd_midi_op` is the driver callback table for note, key pressure, control, NRPN, and sysex handling. Macros name common General MIDI controllers and compose 14-bit controller values. APIs include `snd_midi_process_event()`, `snd_midi_channel_set_clear()`, `snd_midi_channel_alloc_set()`, and `snd_midi_channel_free_set()`.

## Control Flow
A driver allocates a channel set, supplies operation callbacks, and passes incoming sequencer events to `snd_midi_process_event()`. The processor updates channel/controller/note state, interprets MIDI modes and sysex where supported, and invokes backend callbacks for the actions the driver must perform. Clear and free helpers reset or release the channel set.

## Dependencies
The header depends on the ALSA sequencer kernel interface and sequencer event structures. It assumes MIDI controller definitions from the sequencer UAPI and backend driver private data attached to channel or channel-set objects.

## Integration Points
It is used by synthesizer and wavetable-style sequencer clients that accept ALSA sequencer events but need normalized MIDI channel state and callbacks. It complements `seq_kernel.h` port callbacks by handling MIDI semantics after an event reaches the port.

## Risks
Controller arrays are fixed at 128 entries and symbolic macros index directly into them. Backends must handle callbacks consistently with the maintained channel state, especially for note termination, sustain/sostenuto, RPN/NRPN, and sysex mode changes. Channel count and event channel numbers must be validated by the implementation.

## Test and Build Signals
Build signals include MIDI emulator users compiling against sequencer types. Runtime signals include correct program/control/note state after sequencer MIDI events, proper GM/GS/XG sysex interpretation, no invalid channel indexing, and backend callbacks receiving expected channel objects.
