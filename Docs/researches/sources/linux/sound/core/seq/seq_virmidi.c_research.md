# Research: sources/linux/sound/core/seq/seq_virmidi.c

## Purpose
`seq_virmidi.c` implements virtual raw MIDI devices backed by ALSA sequencer ports. It lets rawmidi applications communicate with arbitrary sequencer clients while preserving per-open rawmidi buffering.

## Important APIs/Data Structures
The exported constructor is `snd_virmidi_new()`. The file uses `struct snd_virmidi_dev` as the device-level bridge and per-open `struct snd_virmidi` objects with a MIDI parser, substream, event, trigger flag, and output work item. It defines rawmidi input/output ops and rawmidi global register/unregister ops.

## Control Flow
Device creation allocates a rawmidi device with input/output substreams, initializes the virmidi bridge, and installs operations. Registration in dispatch mode creates a sequencer kernel client and duplex port. Rawmidi output is processed asynchronously by workqueue: bytes are encoded to sequencer events and dispatched. Sequencer input events are decoded to MIDI bytes and delivered to each triggered rawmidi input substream.

## Dependencies
The file depends on ALSA rawmidi, sequencer kernel APIs, MIDI event conversion helpers, wait/workqueue primitives, card/module references, and sequencer port subscription/use callbacks.

## Integration Points
Port subscription controls whether rawmidi output in dispatch mode is accepted, and port use controls whether sequencer events are delivered to rawmidi input. It shares MIDI byte/event conversion logic with `seq_midi.c` through `seq_midi_event.c`.

## Risks
The input file list is protected by rwsem for non-atomic paths and rwlock for atomic paths; incorrect locking can race close with event delivery. Output work must be cancelled on close to avoid use-after-free. Dispatch mode drops rawmidi output when the sequencer port is not subscribed.

## Test/Build Signals
Runtime signals include creation of VirMIDI rawmidi devices and sequencer ports, per-open input delivery, output work draining on close, dispatch vs attach mode behavior, and SysEx forwarding through variable-event dump helpers.
