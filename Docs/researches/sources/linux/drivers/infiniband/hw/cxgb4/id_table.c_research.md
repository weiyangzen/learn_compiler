# Research: sources/linux/drivers/infiniband/hw/cxgb4/id_table.c

## Purpose

`id_table.c` provides a small bitmap-backed allocator for driver resource IDs. It supports linear allocation and an optional pseudo-random allocation mode intended to make returned IDs less predictable and reduce immediate reuse.

## Important APIs/Data Structures

- `struct c4iw_id_table` contains allocator flags, logical start ID, last search hint, maximum count, a spinlock, and the bitmap.
- `c4iw_id_table_alloc()` initializes an ID table and allocates the bitmap.
- `c4iw_id_alloc()` returns a free logical ID or `(u32)-1` when exhausted.
- `c4iw_id_free()` clears a previously allocated logical ID.
- `c4iw_id_table_free()` frees the bitmap.
- Flags from `iw_cxgb4.h` are `C4IW_ID_TABLE_F_RANDOM` and `C4IW_ID_TABLE_F_EMPTY`.

## Control Flow

Initialization records the logical start, flags, maximum count, initializes the lock, allocates a zeroed bitmap, chooses the initial `last` hint, and optionally marks the first `reserved` entries as already allocated unless `C4IW_ID_TABLE_F_EMPTY` is set.

Allocation takes the spinlock with IRQ save, searches for the next zero bit at or after `last`, wraps to the first zero bit if needed, marks the found bit, advances `last` either to `obj + 1` or by a random skip below `RANDOM_SKIP`, wraps `last` to zero if needed, then returns `obj + start`. If the bitmap is full, it returns `(u32)-1`.

Free subtracts `start` from the logical ID, takes the lock, clears the bit, and unlocks.

## Dependencies

The file depends on Linux bitmap helpers, spinlocks, random number generation, and allocator constants/structure declarations from `iw_cxgb4.h`.

## Integration Points

The allocator backs resource tables in `struct c4iw_resource`, including TPT/STAG, QID, PDID, and SRQ tables as declared in `iw_cxgb4.h`. Higher-level code in this driver calls wrappers such as `c4iw_get_resource()`, `c4iw_put_resource()`, `c4iw_get_cqid()`, and `c4iw_get_qpid()` that are declared in the header and ultimately use these allocation semantics.

## Risks

- `c4iw_id_free()` does not validate that `obj` is within range after subtracting `start`; callers must pass only IDs allocated from the table.
- `(u32)-1` is the exhaustion sentinel, so callers must not treat it as a valid logical ID.
- Random mode advances only the search hint and does not provide cryptographic unpredictability.
- Reserved entries are only marked when the table is not initialized as empty; callers must choose flags consistently with their resource model.

## Test/Build Signals

- Unit-style tests should cover sequential allocation, wraparound, exhaustion, free-and-reallocate, nonzero `start`, reserved ranges, empty-table mode, and random mode staying within bounds.
- Concurrency tests should allocate/free from interrupt-safe contexts or parallel callers and verify no duplicate IDs.
- Build signals are simple: bitmap, random, and spinlock API compatibility.
