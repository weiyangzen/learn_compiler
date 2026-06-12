# Research: sources/linux/include/linux/ring_buffer.h

## Purpose
This header declares the generic tracing ring-buffer API used by ftrace and related tracing users. It defines event record layout, event type encoding, allocation/resizing, producer reservation/commit, consumer iteration, wait/poll, statistics, timestamp handling, page reads, mmap support, and remote buffer descriptors.

## Important APIs/data structures
`struct ring_buffer_event` encodes `type_len` and `time_delta` plus payload words. `enum ring_buffer_type` distinguishes padding, time-extend, absolute timestamp, and small/extended data records. Important APIs include allocation macros with per-call lock classes, reserve/commit/write/discard, peek/consume, iterator lifecycle, reset/resize/free, enable/disable recording globally or per CPU, stats queries, timestamp configuration, read-page helpers, entry/page header printing, sub-buffer order controls, mmap map/unmap helpers, descriptor walking, and remote-buffer allocation.

## Control flow
Writers reserve an event, fill its data, then commit or discard it. Consumers peek/consume per-CPU buffers or use iterators for stable-ish reads. Wait/poll helpers block until data or fullness conditions are met. Record enable/disable gates producer activity, while reset and resize alter buffer state. mmap support exports metadata and page descriptors for user mapping.

## Dependencies
The header depends on memory-management, seq_file, poll, trace mmap UAPI, lock class keys, guard macros, file/vma types, page sizing helpers, and tracing sequence types.

## Integration points
It integrates tracing event producers, tracefs readers, poll/select, CPU hotplug preparation, mmap trace consumers, and optional buffer swapping when `CONFIG_RING_BUFFER_ALLOW_SWAP` is enabled.

## Risks
Reserve/commit pairing is critical: discarded events must not be committed. Per-CPU selection and CPU hotplug must be handled correctly. Timestamp mode and event type encoding must match ring-buffer internals. mmap descriptor sizing must account for metadata and data pages without overflow.

## Test/build signals
Build signals include tracing and ftrace code compiling with `CONFIG_RING_BUFFER` options. Runtime signals include trace event recording/reading, wait/poll wakeups, lost/overrun counters, timestamp normalization, resize/reset behavior, mmap trace readers, and CPU hotplug tests.
