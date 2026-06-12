# Research: sources/linux/include/sound/seq_virmidi.h

## Purpose
This header defines ALSA virtual raw MIDI devices backed by sequencer ports. It lets rawmidi file operations route data to an attached or internally created sequencer port.

## Important APIs and Data Structures
`struct snd_virmidi` is per-open-file state with list linkage, sequencer mode, client/port IDs, trigger flag, MIDI parser, current sequencer event, parent device, rawmidi substream, and output work item. `struct snd_virmidi_dev` stores card/rawmidi device pointers, mode, sequencer client and port IDs, flags, locks, and open-file list. Flags include `SNDRV_VIRMIDI_SUBSCRIBE` and `SNDRV_VIRMIDI_USE`; modes include `SNDRV_VIRMIDI_SEQ_NONE`, `SNDRV_VIRMIDI_SEQ_ATTACH`, and `SNDRV_VIRMIDI_SEQ_DISPATCH`. The public creation API is `snd_virmidi_new()`.

## Control Flow
A sound driver creates a virtual rawmidi device with `snd_virmidi_new()`. Each open rawmidi file gets a `snd_virmidi` instance with its own MIDI parser. In attach mode, rawmidi input/output is routed to an existing sequencer client/port. In dispatch mode, virmidi creates a sequencer port and dispatches events to subscribers.

## Dependencies
The header depends on ALSA rawmidi structures, MIDI event encoder/decoder support, Linux list and locking primitives, and workqueues. It also relies on sequencer client/port IDs managed outside this header.

## Integration Points
It bridges applications using raw MIDI device files with ALSA sequencer clients and subscribers. It uses `seq_midi_event.h` to translate byte streams to sequencer events and vice versa.

## Risks
Per-file parser state must remain isolated or MIDI running status can leak between opens. The open-file list is protected by both rwlock and rwsem fields, so implementations must use the right lock for traversal versus mutation. Attach mode depends on external sequencer endpoints being valid.

## Test and Build Signals
Build signals include virmidi users compiling with rawmidi and sequencer support. Runtime signals include rawmidi open/close, event routing in attach and dispatch modes, correct parser behavior per open file, safe output work cancellation, and no list corruption under concurrent opens.
