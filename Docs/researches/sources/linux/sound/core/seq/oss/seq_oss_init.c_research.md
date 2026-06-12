# Research: sources/linux/sound/core/seq/oss/seq_oss_init.c

Purpose

This file manages the lifecycle of the OSS sequencer kernel client and per-open OSS sequencer sessions. It creates the system receiver port, tracks active applications, allocates ports/queues/timers/read-write queues, and performs reset and cleanup.

Important APIs/Data Structures

- Public APIs include `snd_seq_oss_create_client`, `snd_seq_oss_delete_client`, `snd_seq_oss_open`, `snd_seq_oss_release`, `snd_seq_oss_reset`, and proc info readers.
- Module parameter `maxqlen` controls maximum OSS queue length.
- Static state includes `system_client`, `system_port`, `num_clients`, and `client_table`.
- `async_lookup_work` triggers asynchronous MIDI port discovery.

Control Flow

Module setup calls `snd_seq_oss_create_client`, which creates the OSS sequencer kernel client, creates a receiver port, subscribes it to system announcements, and schedules MIDI port lookup. Open allocates `seq_oss_devinfo`, selects a free application slot, discovers synth/MIDI devices, creates a per-application port, creates a locked queue, initializes read/write queues according to file mode, creates a timer, stores private data, and opens mapped devices for the selected mode. Release removes the client slot, resets devices and queues, cleans up synth/MIDI state, detaches the port, and deletes the queue.

Dependencies

It depends on shared OSS headers for device, synth, MIDI, queues, timer, and event callbacks, plus ALSA kernel-client control APIs through `snd_seq_kernel_client_ctl`. Kernel workqueue support is used for asynchronous port lookup.

Integration Points

`seq_oss.c` calls this file from module init and file operations. `seq_oss_event.c` is registered as the per-port event input callback. `seq_oss_midi.c` receives system port announcements and lookup requests. `seq_oss_timer.c`, readq, and writeq are allocated per session.

Risks

Failure paths must free partially initialized synth, MIDI, port, queue, readq, writeq, and timer state. `client_table` indexing and `num_clients` must remain consistent. Announcement handling must ignore the OSS client itself and avoid sleeping in atomic context.

Test/Build Signals

Open and close `/dev/sequencer` and `/dev/music` under read-only, write-only, read/write, and nonblocking flags. Confirm no leaks on failure injection, queue deletion errors are reported, and MIDI ports appear/disappear in response to system announcements.
