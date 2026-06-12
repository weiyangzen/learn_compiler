# Research: sources/linux/fs/netfs/rolling_buffer.c

## Purpose
`rolling_buffer.c` implements a producer/consumer rolling buffer backed by linked `folio_queue` objects. Netfs read and write issue paths use it to track folios while collectors independently consume completed ranges.

## Important APIs/Data Structures
- Exports `netfs_folioq_alloc()` and `netfs_folioq_free()`.
- Provides `rolling_buffer_init()`, `rolling_buffer_make_space()`, `rolling_buffer_load_from_ra()`, `rolling_buffer_append()`, `rolling_buffer_delete_spent()`, and `rolling_buffer_clear()`.
- Uses `struct rolling_buffer`, `struct folio_queue`, folio batch release, `next_head_slot`, and mark bits for folios that need put on cleanup.

## Control Flow
Initialization allocates an empty queue and points head/tail and the master iterator at it. Producers call `make_space()` before appending or loading readahead; if the current head is full, a new queue is allocated and published with release ordering. Readahead loading fills available slots from `__readahead_batch()` and updates iterator count and next-head slot. Append adds one folio, optional marks, updates iterator count, and publishes the slot. Consumers delete spent tail queues but keep the final empty queue to preserve independent head/tail movement. Clear releases marked folios and all queue objects.

## Dependencies
Depends on folio_queue APIs, pagecache/readahead helpers, `netfs_n_folioq` stats, and tracepoints.

## Integration Points
Read issue paths load readahead folios. Write issue and copy-to-cache paths append folios. Read/write collectors delete spent queues and final request cleanup clears remaining queues.

## Risks
Producer/consumer concurrency depends on release stores for queue links and head-slot publication. Deleting spent queues while the iterator points at them is guarded by moving the iterator when adding a new queue, but misuse can leave dangling iterator state. Mark-bit semantics must match cleanup ownership or folios may leak refs or be put incorrectly.

## Test/Build Signals
Runtime signals include `netfs_n_folioq`, folio_queue trace events, successful large readahead/writeback spanning multiple queue objects, and no iterator use-after-free reports under concurrent collection.
