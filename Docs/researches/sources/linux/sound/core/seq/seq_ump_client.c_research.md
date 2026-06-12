# Research: sources/linux/sound/core/seq/seq_ump_client.c

## Purpose
`seq_ump_client.c` binds ALSA UMP rawmidi endpoints to sequencer kernel clients and ports. It exposes one endpoint port plus group ports, handles raw UMP input/output, and notifies sequencer subscribers about endpoint or function-block changes.

## Important APIs/Data Structures
Private state includes `struct seq_ump_client`, which stores the assigned `snd_ump_endpoint`, sequencer client id, open counts, output rawmidi file, input parser buffer, UMP info shadow pointers, and notification work. `struct seq_ump_input_buffer` tracks partial UMP packets. The module registers a `snd_seq_driver` for `SNDRV_SEQ_DEV_ID_UMP`.

## Control Flow
Probe allocates a sequencer client for the endpoint, records endpoint/block info pointers, sets MIDI protocol and group filters, creates group ports, creates fixed endpoint port 0, and installs `seq_ump_ops` into the endpoint. Incoming UMP words are wrapped in `snd_seq_ump_event` and dispatched to subscribers. Sequencer UMP output events write raw words to the endpoint output stream. Endpoint and function-block notifications update client/port metadata and broadcast system events.

## Dependencies
The file depends on ALSA UMP/rawmidi core, sequencer kernel-client APIs, sequencer device registration, client manager accessors, and system notification helpers.

## Integration Points
It creates ports consumed by normal sequencer delivery and by `seq_ump_convert.c` conversion decisions. UMP core calls the installed `snd_seq_ump_ops` callbacks for input and metadata changes.

## Risks
Open counts are per direction and protected by the endpoint open mutex; imbalanced subscribe/use callbacks can keep rawmidi streams open. Group filters must be updated when groups become active/inactive, or events may be incorrectly dropped. Port updates compare only capability and name, so other metadata changes may require additional handling.

## Test/Build Signals
Build requires UMP and sequencer support. Runtime signals include endpoint/group sequencer ports, raw UMP pass-through, group filtering, protocol switch notifications, endpoint rename propagation, and function-block change broadcasts.
