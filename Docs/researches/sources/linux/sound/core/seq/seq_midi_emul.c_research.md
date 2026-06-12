# Research: sources/linux/sound/core/seq/seq_midi_emul.c

## Purpose
`seq_midi_emul.c` maintains driver-independent MIDI channel state for devices that emulate MIDI behavior in software or need normalized GM/GS/XG controller handling.

## Important APIs/Data Structures
Exported APIs are `snd_midi_process_event()`, `snd_midi_channel_set_clear()`, `snd_midi_channel_alloc_set()`, and `snd_midi_channel_free_set()`. The file operates on `struct snd_midi_channel_set`, `struct snd_midi_channel`, and callback table `struct snd_midi_op`.

## Control Flow
`snd_midi_process_event()` validates the event and target channel, normalizes note-on velocity zero to note-off, updates channel state, and invokes driver callbacks for notes, controllers, pressure, pitch bend, RPN/NRPN, and SysEx. Controller handling updates switch values, sustain/sostenuto note release state, bank/drum mode, reset controllers, and all-notes/all-sounds operations. SysEx parsing recognizes GM-on, GS reset/control messages, and XG-on sequences, adjusts mode/channel state, then forwards parsed status to the driver callback.

## Dependencies
The file depends on sequencer event definitions, `seq_memory.c` variable-event expansion for SysEx, and MIDI constants from `<sound/asoundef.h>`. It is a helper module rather than a device-registration module.

## Integration Points
Synth drivers can call `snd_midi_process_event()` from their sequencer port input path and supply `snd_midi_op` callbacks to translate normalized state changes into hardware or software actions. Allocation helpers provide channel sets used as persistent per-synth state.

## Risks
SysEx parsing only expands into a fixed 64-byte buffer in the main event path, so longer messages are ignored by this emulation layer. MIDI mode transitions reset significant channel state, which can surprise callers if they expect raw controller preservation. Callback pointers are optional, so missing callbacks silently suppress behavior.

## Test/Build Signals
Build coverage comes from ALSA sequencer MIDI emulation. Useful runtime checks include note state with sustain/sostenuto, RPN pitch-bend range updates, GM/GS/XG SysEx mode changes, and correct callback invocation for all-notes/all-sounds events.
