# Research: sources/linux/include/uapi/sound/asequencer.h

## Purpose
This header defines the ALSA sequencer UAPI for MIDI-style event routing, scheduling, client/port management, queue timing, subscriptions, event filtering, and UMP-capable sequencer clients.

## Important APIs and Data Structures
The event namespace is a set of `SNDRV_SEQ_EVENT_*` constants for system, note, control, synchronization, queue, status, user, variable-length, and UMP notification events. Addressing uses `struct snd_seq_addr`, `struct snd_seq_connect`, client constants, broadcast/subscriber address values, and direct queue dispatch value.

Event payloads include `snd_seq_ev_note`, `snd_seq_ev_ctrl`, raw data containers, `snd_seq_ev_ext`, `snd_seq_result`, timestamps, queue-control structures, quoted events, UMP notifications, `union snd_seq_event_data`, `struct snd_seq_event`, and `struct snd_seq_ump_event`. Management structures include system/running info, client info/pool, remove criteria, port info, queue info/status/tempo/timer/client, port subscriptions, subscription queries, and `snd_seq_client_ump_info`. IOCTLs are exported as `SNDRV_SEQ_IOCTL_*`.

## Control Flow
A userspace sequencer client opens the sequencer device, queries or sets client info, creates ports and optional queues, subscribes ports, then writes sequencer events or reads delivered events. Scheduled events are timestamped by tick or real time and routed through queues; direct events bypass queue scheduling. Administrative IOCTLs mutate clients, ports, queues, subscriptions, and filters.

## Dependencies
It includes `sound/asound.h` for protocol-version helpers and ALSA timer IDs. Several structures contain userspace pointers or packed fields, so 32-bit/64-bit compatibility is a central dependency of the ABI design.

## Integration Points
This header integrates with ALSA raw MIDI, timer, control, and UMP device information. MIDI applications, sequencers, bridges, and kernel clients use it to route messages between ports. The UMP additions connect MIDI 2.0 endpoint/block metadata from `asound.h` to sequencer clients.

## Risks
Only 8 bits are available for event flags, so combining timestamp, length, priority, and UMP flags needs careful masking. Variable-length events reference external memory and need compat handling. The listed source shows a duplicate `queue` member in `struct snd_seq_ev_queue_control`, which would be a compile failure in this copy if built unchanged. Pointer-containing structures are sensitive for 32-bit userspace on 64-bit kernels.

## Test and Build Signals
Build tests should include userspace and compat configurations and catch duplicate-field regressions. Functional tests should create a client/port, send fixed and variable events, schedule queue events, query subscriptions, exercise remove filters, and validate UMP client info paths.
