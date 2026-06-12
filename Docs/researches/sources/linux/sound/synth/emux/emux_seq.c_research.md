# Research: sources/linux/sound/synth/emux/emux_seq.c

## Purpose
Implements the ALSA sequencer interface for EMUX synths. It creates kernel clients and MIDI ports, wires sequencer events into MIDI emulation callbacks, manages usage references, resets ports, and optionally creates virtual rawmidi devices attached to sequencer ports.

## Important APIs/data structures
- `emux_ops` maps MIDI emulation callbacks to EMUX note, control, NRPN, and SysEx handlers.
- `snd_emux_init_seq()` creates the kernel sequencer client and configured ports.
- `snd_emux_create_port()` allocates a `struct snd_emux_port`, MIDI channel set, optional effect storage, and attaches a sequencer port.
- `snd_emux_event_input()` calls `snd_midi_process_event()`.
- `snd_emux_inc_count()` and `snd_emux_dec_count()` manage module references and active-use counters.
- `snd_emux_init_virmidi()` and `snd_emux_delete_virmidi()` manage virtual MIDI devices.

## Control flow
- Sequencer init creates a kernel client named from `emu->name`, bounds `emu->num_ports`, and creates each port with 16 channels and standard MIDI type flags.
- On port use, the port is reset and module references are acquired for the EMUX owner and card module.
- On unuse, sounds are stopped and references are released; if no users remain, all voices are terminated.
- Virtual MIDI setup creates rawmidi devices and attaches each one to the corresponding sequencer client/port.

## Dependencies
- ALSA sequencer, MIDI emulation, rawmidi/virmidi, module reference, and internal EMUX APIs.
- Optional raw effect support from `emux_effect.c`.

## Integration points
- Called from `snd_emux_register()` and `snd_emux_free()`.
- Feeds events into `emux_synth.c`, `emux_nrpn.c`, and optional effect handling through the `emux_ops` table.
- Provides sequencer ports consumed by user MIDI clients and virmidi devices.

## Risks
- `snd_emux_create_port()` mutates the callback structure passed by caller to install private data/free callbacks.
- If virtual MIDI port count exceeds actual sequencer port count, `emu->ports[i]` access depends on caller configuration being coherent.
- Usage accounting must stay balanced across normal sequencer ports and OSS-created ports.

## Test/build signals
- Sequencer registration should create the expected number of ports with MIDI GM/GS/XG/hardware/synth type flags.
- Subscription tests should verify module reference acquisition/release and all-sounds-off on unuse.
- Virmidi tests should confirm rawmidi devices attach to valid sequencer ports.
