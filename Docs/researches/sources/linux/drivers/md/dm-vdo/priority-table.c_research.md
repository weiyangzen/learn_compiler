# Research: sources/linux/drivers/md/dm-vdo/priority-table.c

## Purpose
`priority-table.c` implements a bounded integer-priority queue with O(1) enqueue, remove, emptiness check, and highest-priority dequeue. It is built from one circular list per priority plus a 64-bit non-empty bucket bitmap.

## Important APIs and Data Structures
- Public functions: `vdo_make_priority_table()`, `vdo_free_priority_table()`, `vdo_reset_priority_table()`, `vdo_priority_table_enqueue()`, `vdo_priority_table_dequeue()`, `vdo_priority_table_remove()`, and `vdo_is_priority_table_empty()`.
- `MAX_PRIORITY` is 63 because the search vector is a single `u64`.
- `struct bucket` stores a list head and priority.
- `struct priority_table` stores maximum priority, non-empty `search_vector`, and flexible array of buckets.

## Control Flow
- Creation validates max priority, allocates buckets, initializes each bucket list, and clears the search vector.
- Enqueue moves the caller-owned `list_head` to the tail of the target bucket and sets that priority bit.
- Dequeue uses `ilog2(search_vector)` to find the highest non-empty priority, removes the oldest list entry in that bucket, and clears the bit if the bucket empties.
- Remove unlinks a specific entry if it is on a list and clears its bucket bit when the list becomes empty.
- Free resets bucket lists first to avoid leaving entries linked to freed bucket heads.

## Dependencies
- Kernel dependencies: linked lists and `ilog2`.
- VDO dependencies: memory allocation, assertions, errors, and status codes.

## Integration Points
- Suitable for VDO work queues or schedulers where priority range is small and entries already contain `struct list_head`.
- Does not own queued entries; ownership remains with callers.

## Risks
- Priority values above `max_priority` are only logged through assertion in enqueue; callers should validate before enqueueing.
- `vdo_reset_priority_table()` unlinks bucket heads but does not walk or reinitialize each queued entry, so callers must not expect entry ownership cleanup.
- `vdo_priority_table_remove()` cannot prove the entry belongs to this table.

## Test/Build Signals
- Build requires list and log2 support.
- Tests should cover priority ordering, FIFO ordering within one priority, removal from middle/head/tail, reset behavior, empty dequeue, max priority 63, and rejection of larger max priority.
