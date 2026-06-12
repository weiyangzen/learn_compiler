# Research: sources/linux/drivers/md/dm-vdo/priority-table.h

## Purpose
`priority-table.h` declares a compact bounded-height priority queue API for entries that embed their own `struct list_head`.

## Important APIs and Data Structures
- `struct priority_table` is opaque.
- Lifecycle APIs are `vdo_make_priority_table()` and `vdo_free_priority_table()`.
- Queue APIs are `vdo_priority_table_enqueue()`, `vdo_priority_table_dequeue()`, `vdo_priority_table_remove()`, `vdo_reset_priority_table()`, and `vdo_is_priority_table_empty()`.
- The documented model is an array of per-priority circular lists with a non-empty hint vector.

## Control Flow
- Callers initialize an embedded list entry, enqueue it with a priority, dequeue the maximum-priority oldest entry, or remove a known entry directly.
- Priority changes are performed by remove then enqueue at the new priority.

## Dependencies
- Includes Linux linked-list definitions.
- Implementation uses VDO allocation/status utilities but callers see only the declared API.

## Integration Points
- Intended for VDO queues where priorities are small non-negative integers and queue entries already have list nodes.
- The API leaves entry storage and ownership to the caller.

## Risks
- Because entries are raw list nodes, double-enqueue or reuse of the same list node for another purpose while queued will corrupt queue state.
- The maximum priority limit is implementation-defined in the C file, so callers should handle `vdo_make_priority_table()` failure.

## Test/Build Signals
- Compile tests should verify callers include this header where priority queues are used.
- Runtime tests should validate entry list initialization and removal semantics.
