# Research: sources/linux/sound/core/seq/seq_dummy.c

Purpose

This file implements the ALSA sequencer dummy MIDI-through client. It creates one or more ports that immediately redirect incoming events to output, useful for connecting applications and devices.

Important APIs/Data Structures

- Module parameters `ports`, `duplex`, and `ump` control port count, duplex capabilities, and UMP conversion mode.
- `struct snd_seq_dummy_port` stores client/port identifiers, capability/type settings, and subscription-related state for each dummy port.
- Module init/exit functions create and remove the dummy kernel client.
- Port callbacks receive events and forward them through the sequencer client manager.

Control Flow

Module init creates a kernel sequencer client, allocates configured ports, sets capabilities according to duplex and UMP options, and installs callbacks. When an event arrives at a dummy port, the callback forwards it out immediately rather than scheduling it. Exit deletes ports and the kernel client.

Dependencies

It depends on the sequencer client manager, ALSA core/initval/asoundef headers, module infrastructure, and memory allocation. UMP behavior depends on sequencer protocol support.

Integration Points

This module uses `snd_seq_create_kernel_client`, port creation ioctls, event dispatch/enqueue helpers, and kernel-client deletion from `seq_clientmgr.c`. It is built via `CONFIG_SND_SEQ_DUMMY` in the sequencer Makefile.

Risks

Forwarding loops are possible when users connect ports cyclically. Port capability flags must reflect duplex settings or applications will subscribe incorrectly. UMP conversion mode must align with client MIDI protocol version.

Test/Build Signals

Build/load `snd-seq-dummy` with different `ports`, `duplex`, and `ump` values. Runtime signals include visible dummy ports, successful subscriptions, immediate event forwarding, and clean unload with active subscriptions removed.
