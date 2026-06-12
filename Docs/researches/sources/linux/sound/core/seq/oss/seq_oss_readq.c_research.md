# Research: sources/linux/sound/core/seq/oss/seq_oss_readq.c

Purpose

This file implements the OSS sequencer read queue used to buffer OSS-format events and MIDI bytes before userspace reads them. It handles queue allocation, locking, polling, waits, timestamps, sysex dumping, and proc reporting.

Important APIs/Data Structures

- `struct seq_oss_readq` is declared in the header and stores queue entries, length, head/tail positions, wait queue, lock, and timeout settings.
- Public APIs include `snd_seq_oss_readq_new`, delete, clear, poll, puts, sysex, put_event, put_timestamp, pick, wait, free, and info read.
- `struct readq_sysex_ctx` assists dumping sysex event payloads into queue records.

Control Flow

Producers call `put_event`, `puts`, `sysex`, or `put_timestamp` to append records and wake waiting readers. `snd_seq_oss_read` locks the queue, calls `pick` to inspect the next record, optionally waits if empty, copies the record to userspace, then calls `free` to advance the queue. Poll checks whether queued records are available.

Dependencies

It depends on OSS event layouts, use locks, Linux wait queues, allocation helpers, and OSS legacy constants. Proc reporting depends on `snd_info_buffer` through the shared device header.

Integration Points

`seq_oss_init.c` allocates and clears read queues per open session. `seq_oss_event.c` and `seq_oss_midi.c` enqueue converted incoming events. `seq_oss_rw.c` consumes the queue from file reads and poll. `seq_oss_ioctl.c` reports queue length and adjusts pre-event timeout.

Risks

Queue overflow can drop events, and timestamp insertion must not reorder data unexpectedly. Locking must protect head/tail/length while allowing interruptible waits. Sysex payload splitting into OSS records can truncate or fragment data if lengths are mishandled.

Test/Build Signals

Runtime tests should read blocking and nonblocking, poll before and after enqueue, push MIDI byte streams and sysex payloads, check timestamp behavior, and confirm queue clear/reset removes pending events.
