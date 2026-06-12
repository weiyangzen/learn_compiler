# Research: sources/linux/lib/parman.c

## Purpose
`parman.c` implements a priority-based linear array manager that keeps items grouped by priority while asking caller callbacks to move and resize backing storage.

## Important APIs/Data Structures
- `struct parman` stores callbacks, private data, selected algorithm, item count, capacity limit, and ordered priority chunks.
- `struct parman_algo` abstracts add/remove strategy; this file implements the linear-sort algorithm.
- Public APIs include `parman_create()`, `parman_destroy()`, `parman_prio_init()`, `parman_prio_fini()`, `parman_item_add()`, and `parman_item_remove()`.

## Control Flow
Priority chunks are inserted in ascending priority order. Adding an item enlarges backing storage when needed, finds the new index after previous used priorities, shifts later priority chunks down one slot via `ops->move()`, and appends the item. Removing an item swaps in the last item of its priority chunk when needed, shifts following chunks up, decrements the count, and shrinks capacity when a resize step is fully unused.

## Dependencies
The implementation depends on kernel lists, slab allocation, exported symbols, and caller-provided `struct parman_ops` for `resize()` and `move()`.

## Integration Points
Consumers use parman when hardware or software tables must preserve priority ordering but item order inside each priority group is irrelevant. Caller state receives concrete move and resize callbacks to update the actual table.

## Risks
All locking is caller-provided. `parman_create()` trusts `ops->algo` as an index into `parman_algos[]`, so invalid values can select out-of-bounds memory. Failed shrink operations are ignored during removal. Move callbacks must handle overlapping logical moves correctly.

## Test/Build Signals
Build coverage should include a consumer of `linux/parman.h`. Tests should cover priority insertion ordering, add-triggered resize, remove-triggered shrink, chunk shifting, empty priority finalization warnings, and callback failure from enlarge.

