# Research: sources/linux/sound/core/seq/oss/seq_oss_rw.c

Purpose

This file implements OSS sequencer file read, write, and poll behavior. It copies OSS event records between userspace and queues, translates outgoing records to ALSA sequencer events, and schedules or dispatches them.

Important APIs/Data Structures

- Public APIs are `snd_seq_oss_read`, `snd_seq_oss_write`, and `snd_seq_oss_poll`.
- `insert_queue` converts one `union evrec` to an ALSA `struct snd_seq_event` and either dispatches immediately or enqueues it on the ALSA sequencer queue.
- It uses `SHORT_EVENT_SIZE`, `LONG_EVENT_SIZE`, `ev_is_long`, and `ev_length` from the event header.

Control Flow

Read checks mode and queue availability, repeatedly picks records from the read queue, waits if blocking and empty, copies records to userspace, and frees queue entries. Write copies 4-byte OSS headers, handles patch-load `SEQ_FULLSIZE`, copies the rest of long records, rejects invalid mode/event combinations, and passes each record to `insert_queue`. `insert_queue` consumes timer commands, converts normal events, stamps the current tick, and either dispatches immediately for realtime/stopped timers or enqueues for scheduled delivery. Poll combines read queue readiness with core sequencer write-pool readiness.

Dependencies

It depends on shared device state, read/write queue APIs, synth patch loading, OSS legacy constants, event conversion, timer helpers, and sequencer client manager enqueue/poll APIs.

Integration Points

`seq_oss.c` file operations call these functions. `seq_oss_event.c` does event conversion, `seq_oss_timer.c` supplies timing state, `seq_oss_synth.c` handles patch loads, and `seq_clientmgr.c` receives queued output events.

Risks

The read path appears to compare `ev_len < count` before copying; any boundary logic change should be scrutinized because user-visible short reads can depend on it. User-copy failures, signal interruption, event length validation, and mode checks are central for ABI correctness. Immediate dispatch versus queued enqueue changes timing semantics.

Test/Build Signals

Test short and long event writes, patch-load writes, blocking/nonblocking reads, poll readiness, invalid music-mode old events, timer-controlled scheduled output, and signal interruption during read waits.
