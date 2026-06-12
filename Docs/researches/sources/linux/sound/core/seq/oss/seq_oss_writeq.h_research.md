# Research: sources/linux/sound/core/seq/oss/seq_oss_writeq.h

Purpose

This header defines OSS sequencer write queue state and declares the write-side queue synchronization API.

Important APIs/Data Structures

- `struct seq_oss_writeq` stores owner session, max queue length, output threshold, wait queue state, and synchronization fields.
- Declared APIs allocate/delete/clear queues, synchronize output, wake waiting writers, query free size, and set output threshold.

Control Flow

Open creates the write queue when the file is writable. Write and ioctl paths consult it for capacity and synchronization. Timer or queue callbacks wake it, and release/reset clears or deletes it.

Dependencies

It includes `seq_oss_device.h`, which supplies shared session state, ALSA types, and kernel wait infrastructure.

Integration Points

Used by `seq_oss_init.c`, `seq_oss_rw.c`, `seq_oss_ioctl.c`, and `seq_oss_writeq.c`. It complements the core sequencer client's output pool.

Risks

Callers must check write mode and non-null queue before using it. Threshold changes must stay within `maxlen` to avoid negative free-space behavior.

Test/Build Signals

Build all OSS sequencer objects. Runtime signals include correct writable poll behavior, sync completion, threshold clamping, and clean reset/release with pending output.
