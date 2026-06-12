# Research: sources/linux/sound/core/seq/seq_clientmgr.h

Purpose

This header declares internal sequencer client-manager structures and APIs shared by the sequencer core and in-kernel clients.

Important APIs/Data Structures

- `struct snd_seq_user_client` stores file, owner PID, FIFO, and FIFO pool size for userspace clients.
- `struct snd_seq_kernel_client` stores kernel-client card ownership.
- `struct snd_seq_client` stores client type, permissions, MIDI protocol version, filters, use lock, ports, ioctl mutex, output pool, user/kernel union, and UMP info.
- `struct snd_seq_usage` tracks current and peak client counts.
- Declared APIs initialize the client manager, create/remove device nodes, reference clients, dispatch events, notify subscriptions, deliver events, and operate kernel clients.

Control Flow

Core init calls `client_init_data` and `snd_sequencer_device_init`. File operations and kernel-client users acquire client references with `snd_seq_client_use_ptr` or kernel get/put helpers, operate on ports/pools/FIFOs, then release use locks.

Dependencies

It depends on the sequencer kernel ABI, bitops, FIFO, ports, and use-lock headers. UMP group filter constants come from ALSA sequencer definitions.

Integration Points

Included by `seq_clientmgr.c`, OSS sequencer headers, FIFO users, and other sequencer core components. It exposes `snd_seq_kernel_client_ioctl`, which the OSS sequencer uses for legacy control operations.

Risks

Structure fields are shared inside the sequencer subsystem, so layout or semantic changes can affect many files. Reference counting through `snd_use_lock_t` must be paired correctly. The client protocol and group filter fields influence event compatibility.

Test/Build Signals

Compiling sequencer core and OSS emulation validates header/API consistency. Runtime signals include stable client reference behavior under open/close, dispatch, subscription, and kernel-client operations.
