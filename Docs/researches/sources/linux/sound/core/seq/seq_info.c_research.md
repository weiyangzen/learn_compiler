# Research: sources/linux/sound/core/seq/seq_info.c

Purpose

This file registers and unregisters ALSA sequencer proc info entries for queues, clients, and timer state when procfs support is enabled.

Important APIs/Data Structures

- Static pointers `queues_entry`, `clients_entry`, and `timer_entry` track registered proc entries.
- `create_info_entry` creates an entry and assigns its text read callback.
- Public APIs are `snd_seq_info_init` and `snd_seq_info_done`.

Control Flow

Sequencer init calls `snd_seq_info_init`, which creates proc entries and binds them to readers implemented in client manager and timer code. Sequencer exit calls `snd_seq_info_done`, which frees the entries.

Dependencies

It depends on ALSA info/proc services, sequencer client manager info readers, and sequencer timer info readers. The header provides stubs when procfs is disabled.

Integration Points

`seq.c` calls init/done. `seq_clientmgr.c` provides the clients reader, and timer/queue files provide timer and queue readers. The entries expose runtime sequencer state for diagnostics.

Risks

Partial proc entry creation must be cleaned up correctly on failure or shutdown. Info readers must tolerate concurrent client/queue changes while proc files are read.

Test/Build Signals

Build with `CONFIG_SND_PROC_FS=y` and confirm proc entries appear and can be read. Build without procfs to confirm inline stubs avoid references to this object.
