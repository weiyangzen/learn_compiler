# Research: sources/linux/drivers/md/dm-log-writes.c

## Purpose
`dm-log-writes.c` implements the `log-writes` Device Mapper target. It forwards I/O to a normal data device while asynchronously recording write, flush, FUA, discard, metadata, and user mark events to a separate log device for replay or analysis.

## Important APIs/Data Structures
`struct log_writes_c` stores the data/log devices, log geometry, next log sector, logging state, block lists, wait queue, kthread, and superblock completion. `struct pending_block` captures one logged operation, including copied bio data or mark payload. `struct log_write_super` and `struct log_write_entry` are the on-log metadata formats. Main callbacks include `log_writes_ctr()`, `log_writes_dtr()`, `log_writes_map()`, `normal_end_io()`, `log_writes_status()`, `log_writes_message()`, and `log_writes_io_hints()`.

## Control Flow
Construction opens the data and log devices, records logical sector size, initializes lists and counters, starts `log_writes_kthread()`, and enables flush/discard support. The map callback forwards reads directly. For writes, it allocates a pending block, records flags and sector range, and copies bio pages for later logging. End I/O places completed blocks on either `unflushed_blocks` or `logging_blocks`; flush/FUA wakes the logging thread. The kthread writes per-entry metadata, optional inline data, copied bio payload, and a periodically updated superblock. Destruction splices unflushed blocks into the logging list, writes an end mark, waits for counters to drain, stops the kthread, and releases devices.

## Dependencies
The target depends on Device Mapper target APIs, block bio allocation/submission, kernel threads, pages, completions, wait queues, and optional DAX support. It integrates with block queue limits for discard and logical/physical block sizes.

## Integration Points
`module_dm(log_writes)` registers the target. Users can send a target message `mark <mark data>` to create logical markers in the log. Status reports logged-entry count and highest allocated log sector. Ioctl forwarding is allowed only when the target size matches the backing data device.

## Risks
Logging can be disabled permanently after allocation or log write failures, while normal I/O continues. The log device can fill; the kthread must handle end-sector checks to prevent overruns. Data is copied from write bios to preserve contents after original I/O completes, which creates memory pressure under heavy write load. Discard handling depends on whether the underlying device supports discard and may synthesize discard logging behavior.

## Test/Build Signals
Build signals include successful `log-writes` target compilation with optional DAX callbacks. Runtime tests should verify write/flush/FUA/discard log entries, mark messages, superblock `nr_entries`, behavior when the log device fills or errors, status output including `logging_disabled`, and correct passthrough I/O to the data device.
