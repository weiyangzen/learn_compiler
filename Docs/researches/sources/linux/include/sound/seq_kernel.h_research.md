# Research: sources/linux/include/sound/seq_kernel.h

## Purpose
This header exposes the in-kernel ALSA sequencer client, port, event, and queue interfaces. Kernel drivers use it to create sequencer clients, attach event ports, dispatch events, expand variable-length event payloads, and control sequencer queues.

## Important APIs and Data Structures
Important limits include `SNDRV_SEQ_MAX_QUEUES`, `SNDRV_SEQ_MAX_CLIENTS`, `SNDRV_SEQ_MAX_PORTS`, event pool limits, `SNDRV_SEQ_MAX_HOPS`, and `SNDRV_SEQ_MAX_EVENT_LEN`. `struct snd_seq_port_callback` defines port subscription, use/unuse, event input, and private cleanup callbacks. APIs include `snd_seq_create_kernel_client()`, `snd_seq_delete_kernel_client()`, enqueue/dispatch/control helpers, variable-event expansion and dumping helpers, `snd_seq_set_queue_tempo()`, and port attach/detach. `snd_seq_event_packet_size()` selects normal event versus UMP event packet size.

## Control Flow
Kernel drivers create a sequencer client, attach one or more ports with callback operations and capabilities, then enqueue or directly dispatch `snd_seq_event` packets. Variable-length events can be expanded or dumped through caller-supplied buffers or callbacks. Queue tempo and port detach calls update sequencer state during runtime or teardown.

## Dependencies
The header depends on Linux time types, ALSA sequencer UAPI structures in `asequencer.h`, modules for callback ownership, files for enqueue context, and optional module auto-loading support.

## Integration Points
It is consumed by MIDI synthesizers, virtual MIDI devices, OSS sequencer emulation, UMP clients, and other kernel components that need ALSA sequencer ports. It also provides the shared event-size logic needed for legacy and UMP sequencer packets.

## Risks
Callbacks can run in atomic contexts, so `event_input()` must respect the `atomic` flag. Hop counts guard delivery recursion and must stay within `SNDRV_SEQ_MAX_HOPS`. Variable events can reference user pointers or chained buffers, so expansion must honor size and alignment arguments. Module ownership in port callbacks prevents unloading while callbacks are active.

## Test and Build Signals
Build signals include sequencer clients compiling with and without module support. Runtime signals include kernel client creation/deletion, correct port subscription callbacks, event delivery without hop-limit failures, valid variable-event expansion, and correct packet sizes for UMP and non-UMP events.
