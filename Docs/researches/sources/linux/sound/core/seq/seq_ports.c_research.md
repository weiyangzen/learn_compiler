# Research: sources/linux/sound/core/seq/seq_ports.c

## Purpose
`seq_ports.c` manages ALSA sequencer client ports, including port creation/deletion, port info transfer, subscriber lists, connection/disconnection, and exported attach/detach helpers for kernel drivers.

## Important APIs/Data Structures
Key APIs are `snd_seq_port_use_ptr()`, `snd_seq_port_query_nearest()`, `snd_seq_create_port()`, `snd_seq_delete_port()`, `snd_seq_delete_all_ports()`, `snd_seq_set_port_info()`, `snd_seq_get_port_info()`, `snd_seq_port_connect()`, `snd_seq_port_disconnect()`, `snd_seq_port_get_subscription()`, `snd_seq_event_port_attach()`, and `snd_seq_event_port_detach()`. Core structures come from `seq_ports.h`: `snd_seq_client_port`, `snd_seq_port_subs_info`, and `snd_seq_subscribers`.

## Control Flow
Creation allocates a port, initializes subscription lists and use locks, chooses a requested or auto-probed port number, and inserts it into the client's ordered list. Deletion removes the port from the client list, marks it closing, waits for users, clears source and destination subscriber lists, calls private cleanup, and frees the port. Connections allocate one shared subscriber record, subscribe the source side, then the destination side; disconnect starts from destination to avoid concurrent deletion races.

## Dependencies
The file depends on sequencer client manager APIs, system notification helpers, module refcounting, list/rwlock/rwsem synchronization, and UMP port metadata fields.

## Integration Points
Kernel sequencer clients created by MIDI, UMP, virtual MIDI, and system services use these APIs for port lifecycle. Subscription callbacks open or close underlying devices in `seq_midi.c`, `seq_ump_client.c`, and `seq_virmidi.c`.

## Risks
Subscriber records are linked into two lists and protected by both rwsems and rwlocks; inconsistent deletion ordering can leak or double-free subscribers. Module references are taken on subscribe and released on unsubscribe, so callback failure paths must preserve counts. `snd_seq_delete_all_ports()` must notify port exits without leaving the client list inconsistent.

## Test/Build Signals
Functional signals include successful port listing/query, exclusive subscription enforcement, duplicate subscription rejection, callback open/close count behavior, and port deletion while subscribed from both source and destination sides.
