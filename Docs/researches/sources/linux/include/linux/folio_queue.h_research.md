# Research: sources/linux/include/linux/folio_queue.h

## Purpose
This header defines `struct folio_queue`, a linked segment used to hold ordered folio buffers for queue-style consumers such as iterators. Each segment embeds a `folio_batch`, per-slot folio order data, two mark bitmaps, and explicit next/previous links.

## Important APIs/Data Structures
- `struct folio_queue` contains `vec`, `orders[]`, `next`, `prev`, `marks`, `marks2`, request/debug ids, and a compile-time guard that the mark bitmaps can cover all slots.
- `folioq_init()` initializes an empty segment and trace request id.
- `folioq_nr_slots()`, `folioq_count()`, and `folioq_full()` report capacity and occupancy.
- Mark helpers manage two independent one-bit mark sets per slot.
- `folioq_append()` and `folioq_append_mark()` append a folio and store `folio_order()`.
- `folioq_folio()`, `folioq_folio_order()`, and `folioq_folio_size()` read slot contents and derived size.
- `folioq_clear()` nulls a slot and clears both marks without reducing occupancy.

## Control Flow
A queue producer initializes a segment, appends folios until `folioq_full()`, links additional segments as needed, and uses marks to annotate per-folio state. Consumers access slots directly or through an external iterator and clear slots when processed.

## Dependencies
The header depends on `folio_batch.h` and `mm.h` for folio definitions, order extraction, page size, and bit operations.

## Integration Points
It supports `ITER_FOLIOQ`-style buffering and other core I/O paths that need a lock-light chain of folio segments.

## Risks
Append helpers do not check capacity. Slot access does not bounds-check and can return undefined pointers or default order values for never-added slots. Clearing a slot does not compact the segment or reduce count, so fullness remains based on historical appends.

## Test/Build Signals
Build signals include the `FOLIO_BATCH_SIZE <= BITS_PER_LONG` guard. Runtime tests should verify append order storage, mark independence, clear behavior, linked segment traversal, and callers extending queues before overflow.
