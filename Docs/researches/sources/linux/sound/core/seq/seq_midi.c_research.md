# Research: sources/linux/sound/core/seq/seq_midi.c

## Purpose
`seq_midi.c` exposes hardware raw MIDI subdevices as ALSA sequencer ports. It converts incoming raw MIDI bytes into sequencer events and converts outgoing sequencer events back into raw MIDI bytes.

## Important APIs/Data Structures
The private `struct seq_midisynth` binds a card, rawmidi device/subdevice, sequencer client/port, rawmidi input/output files, and a `snd_midi_event` parser. `struct seq_midisynth_client` groups per-card ports. The module registers a `snd_seq_driver` with probe/remove callbacks for `SNDRV_SEQ_DEV_ID_MIDISYNTH`.

## Control Flow
Probe inspects rawmidi input/output subdevice counts, creates or reuses a per-card kernel sequencer client, allocates one `seq_midisynth` per port, and creates sequencer ports with subscription/use callbacks. Input subscription opens the rawmidi input stream, configures buffering, installs `snd_midi_input_event()`, and dispatches encoded sequencer events to subscribers. Output use opens rawmidi output; `event_process_midi()` decodes fixed events with `snd_midi_event_decode()` or streams SysEx through `snd_seq_dump_var_event()`.

## Dependencies
This file depends on ALSA rawmidi, sequencer kernel client APIs, sequencer device registration, and `seq_midi_event` parsing/formatting helpers. It uses module parameters `input_buffer_size` and `output_buffer_size`.

## Integration Points
It bridges rawmidi device discovery from `seq_device.c` into sequencer port creation. Port callbacks integrate with `seq_ports.c` subscription counting so rawmidi streams open only on first subscription/use and close on last unsubscription/unuse.

## Risks
Output overflow is handled as `-ENOMEM` and resets decode state after failed writes, so sustained backpressure can drop MIDI translation state. Probe error paths allocate multiple ports and must detach already-created ports correctly. Subdevice count truncation to the port-numbering range can hide excess rawmidi subdevices.

## Test/Build Signals
Build requires sequencer and rawmidi support. Runtime signals include kernel client creation, visible sequencer ports named from rawmidi info, successful subscribe/use open paths, and MIDI byte/event round trips including SysEx.
