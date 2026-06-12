# Research: sources/linux/sound/core/seq/oss/seq_oss_readq.h

Purpose

This header defines the OSS sequencer read queue structure and declares queue operations used by read, MIDI, event, ioctl, and proc paths.

Important APIs/Data Structures

- `struct seq_oss_readq` contains a `seq_oss_devinfo` owner, circular queue storage, queue length/count fields, spinlock, wait queue, and pre-event timeout.
- Locking macros wrap spin lock/unlock around queue operations.
- Declared APIs cover allocation, deletion, clearing, polling, enqueueing byte/event/sysex/timestamp records, picking/freeing entries, waiting, and proc reporting.

Control Flow

Writers enqueue OSS `union evrec` records and wake waiters. Readers lock, pick, copy, and free records. Poll registers the file with the wait queue and reports readability when entries exist.

Dependencies

It includes `seq_oss_device.h` and relies on `union evrec` from `seq_oss_event.h` in implementation users. Linux wait queues and spinlocks are available through shared headers.

Integration Points

Used by `seq_oss_init.c`, `seq_oss_rw.c`, `seq_oss_event.c`, `seq_oss_midi.c`, and `seq_oss_ioctl.c`. It is the ABI buffering layer for OSS sequencer reads.

Risks

Callers must hold the queue lock for pick/free operations. Incorrect max length or pre-event timeout handling can cause dropped data or unexpected blocking behavior.

Test/Build Signals

Build OSS sequencer with read queue users. Runtime tests should validate queue allocation, clear, blocking wait interruption, poll readiness, and proper OSS record lengths on read.
