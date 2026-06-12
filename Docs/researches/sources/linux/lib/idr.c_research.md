# Research: sources/linux/lib/idr.c

## Purpose

This file implements IDR and IDA allocation helpers. IDR maps integer IDs to pointers using radix-tree/XArray machinery, while IDA allocates integer IDs without associated pointers using compact per-slot bitmaps or value entries.

## Important APIs/Data Structures

- IDR APIs include `idr_alloc_u32()`, `idr_alloc()`, `idr_alloc_cyclic()`, `idr_remove()`, `idr_find()`, `idr_for_each()`, `idr_get_next_ul()`, `idr_get_next()`, and `idr_replace()`.
- IDA APIs include `ida_alloc_range()`, `ida_find_first_range()`, `ida_free()`, and `ida_destroy()`.
- `struct idr` wraps a radix-tree root, a base offset, and cyclic allocation state.
- `struct ida` wraps an XArray; entries are either small `xa_mk_value()` bitsets or allocated `struct ida_bitmap` bitmaps.
- `IDA_BITMAP_BITS`, `BITS_PER_XA_VALUE`, `XA_FREE_MARK`, and XArray state objects drive allocation granularity and free-slot tracking.

## Control Flow

IDR allocation normalizes the requested ID by `idr_base`, obtains a free radix-tree slot up to the inclusive maximum, stores the ID back to `nextid` before publishing the pointer, replaces the slot, and clears the free tag. Cyclic allocation starts from `idr_next` and wraps once on `-ENOSPC`. Removal and lookup translate IDs by the base and delegate to radix-tree operations. Iteration uses radix-tree iterators and RCU-safe dereference patterns.

IDA allocation locks the XArray, finds a marked entry with free bits, searches the relevant value or bitmap for a zero bit, stores a compact value entry for small IDs when possible, upgrades to a bitmap when needed, and clears the free mark when a bitmap is full. If memory is needed while holding the lock, it drops the lock, allocates with the caller's GFP flags, and retries. Free validates the bit was allocated, clears it, restores the free mark, deletes empty entries, and warns on invalid frees. Destroy walks and clears all entries, freeing bitmap allocations.

## Dependencies

- Uses radix-tree compatibility APIs, XArray APIs, bitmap helpers, spinlock/IRQ-save locking, RCU dereference helpers, and slab allocation.
- Depends on `<linux/idr.h>` for public types and constants.
- Uses `xa_is_internal()`, `xa_is_retry()`, value entries, XArray marks, and XArray state retry helpers.

## Integration Points

- IDR is used by subsystems that need stable integer handles to objects.
- IDA is used by subsystems that only need unique integer IDs and want lower memory overhead.
- IDR callers provide their own locking for modifications; IDA owns its XArray locking internally.
- RCU read-side lookup/iteration is supported when object lifetimes are separately protected.

## Risks

- IDR modification is not internally serialized, so concurrent writers must lock externally.
- IDR IDs are adjusted by `idr_base`; callers must be careful with underflow-like unsigned subtraction when passing IDs below the base.
- `idr_find()` returning NULL can mean either no entry or a stored NULL pointer.
- `ida_free()` warns if the ID was not allocated; double frees or wrong IDA instances are visible as warnings rather than silent no-ops.
- IDA compaction between value entries and bitmaps requires careful handling of allocation failures and XArray retry state.

## Test/Build Signals

- Exported symbols provide broad link-time coverage for IDR/IDA users.
- Runtime tests should cover range boundaries, cyclic wrap, base offsets, replacement of missing IDs, iteration under concurrent-like mutations, IDA value-to-bitmap upgrade, freeing last bit, and destroy/reuse.
- The non-kernel debug dump code under `#ifndef __KERNEL__` is a standalone diagnostic path rather than normal kernel build behavior.
