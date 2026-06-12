# Research: sources/linux/sound/core/seq/seq_ports.h

## Purpose
`seq_ports.h` defines the internal port and subscription model for ALSA sequencer clients and declares the port management APIs implemented in `seq_ports.c`.

## Important APIs/Data Structures
`struct snd_seq_subscribers` stores a `snd_seq_port_subscribe` descriptor plus source/destination list links and a refcount. `struct snd_seq_port_subs_info` stores one subscriber list, count, exclusive flag, locks, and open/close callbacks. `struct snd_seq_client_port` contains port address, owner module, name, use lock, source/destination subscription groups, event callback, private data/free callback, capability/type fields, timestamping, UMP direction/group, MIDI1 flag, and optional MIDI2 conversion banks.

## Control Flow
Users acquire ports through `snd_seq_port_use_ptr()` or nearest-port queries and release them with `snd_seq_port_unlock()`. Port info is set/get through dedicated helpers, while connect/disconnect APIs manipulate paired source/destination subscription lists.

## Dependencies
The header depends on sequencer kernel structures, UMP conversion state from `<sound/ump_convert.h>`, and `seq_lock.h` use-lock helpers. UMP conversion bank storage is compiled only when `CONFIG_SND_SEQ_UMP` is enabled.

## Integration Points
Client manager code owns each client's port list and calls these helpers for ioctl handling. MIDI, UMP, system, and virtual MIDI drivers populate `snd_seq_port_callback` fields that are copied into `snd_seq_client_port`.

## Risks
Port capability, direction, timestamp, and UMP group fields define dispatch semantics outside this file; inconsistent values can route or convert events incorrectly. The `is_midi1` flag changes UMP conversion behavior and must match endpoint/group capabilities.

## Test/Build Signals
Build signals include sequencer builds with and without `CONFIG_SND_SEQ_UMP`. Runtime checks should verify port creation, query, info round trips, subscription callbacks, UMP group metadata, and automatic direction defaults.
