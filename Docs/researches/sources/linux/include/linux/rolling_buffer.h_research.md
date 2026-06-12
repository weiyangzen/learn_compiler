# Research: sources/linux/include/linux/rolling_buffer.h

## Purpose
This header defines a rolling buffer made of folio queues. It supports producer-side insertion and consumer-side removal while an `iov_iter` tracks buffered data.

## Important APIs/Data Structures
`struct rolling_buffer` stores head and tail `folio_queue` pointers, an `iov_iter`, and head/tail slot indices. `struct rolling_buffer_snapshot` records a current folio queue, slot, and order for snapshot reading. Public APIs include `rolling_buffer_init()`, `rolling_buffer_make_space()`, `rolling_buffer_load_from_ra()`, `rolling_buffer_append()`, `rolling_buffer_delete_spent()`, `rolling_buffer_clear()`, and inline `rolling_buffer_advance()`. `ROLLBUF_MARK_1` and `ROLLBUF_MARK_2` are per-folio queue marks.

## Control Flow
Initialization creates a non-empty queue state. Producers ensure space and append folios or load them from readahead. Consumers advance the iterator and delete spent queue segments from the tail. Snapshots can describe a segment of the rolling buffer without consuming it.

## Dependencies
The header depends on `linux/folio_queue.h` and `linux/uio.h`. Function prototypes also reference `readahead_control` and `folio_batch` types supplied by users or included headers.

## Integration Points
The interface is intended for buffered file/network-style flows that operate on folios and `iov_iter` state, especially where producer and consumer operate at opposite ends of a queue.

## Risks
The buffer invariant says it must never be empty; code that removes the last queue segment can break producer/consumer pointer ownership. Mark bits share internal folio-queue metadata, so external users must not collide with other mark semantics.

## Test/Build Signals
Build users with folio queue and readahead support. Runtime tests should cover initialization, append, readahead load, iterator advancement, spent deletion, clear, snapshot stability, and producer/consumer boundary conditions.
