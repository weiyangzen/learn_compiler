# Research: sources/linux/sound/core/seq/oss/seq_oss_writeq.c

Purpose

This file implements OSS sequencer write-queue tracking and synchronization. It tracks output queue capacity thresholds, waits for scheduled output to drain, wakes writers as timer events complete, and reports free space.

Important APIs/Data Structures

- `struct seq_oss_writeq` is declared in the header and stores owner session, max length, output threshold, wait queue, sync state, and lock/use-lock fields.
- Public APIs include new/delete/clear, `snd_seq_oss_writeq_sync`, wakeup, free-size query, and output-threshold setter.
- It uses ALSA sequencer client write-poll and queue-control behavior indirectly through the core client manager.

Control Flow

Open allocates a write queue. Writes enqueue events through `seq_oss_rw.c` and the core sequencer pool. `SNDCTL_SEQ_SYNC` calls `snd_seq_oss_writeq_sync`, which waits until queued output drains or wakes on timer progress. Timer/event callbacks call wakeup with the current time. Reset clears state; release deletes the queue after waiting for users.

Dependencies

It depends on writeq/event/timer headers, OSS legacy constants, use locks, sequencer client manager helpers, Linux wait queues, allocation, and signal handling.

Integration Points

`seq_oss_init.c` allocates, clears, and deletes write queues. `seq_oss_ioctl.c` syncs and changes thresholds. `seq_oss_rw.c` uses core sequencer enqueue and poll readiness alongside writeq state. `seq_oss_timer.c` and event callbacks provide wakeup timing.

Risks

Sync waits must be interruptible and avoid deadlocks with queue callbacks. Incorrect free-size or threshold calculations can make userspace believe output is writable when the sequencer pool is exhausted, or block unnecessarily.

Test/Build Signals

Runtime tests should fill the output queue, poll for writable state, call `SNDCTL_SEQ_SYNC`, send signals during sync, reset during pending output, and verify threshold ioctl behavior.
