# Research: sources/linux/drivers/android/dbitmap.h

## Purpose
This header provides a small dynamically sized bitmap helper used by Binder to allocate the smallest available descriptor id efficiently while allowing the bitmap to grow and shrink over time.

## Important APIs/Data Structures
- `struct dbitmap`: stores `nbits` and the allocated `unsigned long *map`.
- Lifecycle helpers: `dbitmap_init`, `dbitmap_free`, `dbitmap_enabled`.
- Resizing helpers: `dbitmap_shrink_nbits`, `dbitmap_grow_nbits`, `dbitmap_replace`, `dbitmap_shrink`, `dbitmap_grow`.
- Allocation helpers: `dbitmap_acquire_next_zero_bit`, `dbitmap_clear_bit`.
- Constant: `NBITS_MIN`, the minimum bitmap size.

## Control Flow
The typical flow is initialize with `dbitmap_init()`, then use `dbitmap_acquire_next_zero_bit()` to reserve descriptor ids and `dbitmap_clear_bit()` when ids are freed. When the bitmap fills, callers compute a larger size via `dbitmap_grow_nbits()`, allocate a replacement buffer outside locks if needed, then call `dbitmap_grow()` to validate that growth is still needed and atomically swap maps. Shrink uses the same pattern: `dbitmap_shrink_nbits()` decides whether the last set bit is low enough to justify halving or collapsing to `NBITS_MIN`, and `dbitmap_shrink()` verifies that the stale preallocated replacement is still valid before swapping it in.

## Dependencies
- Linux bitmap primitives and memory allocation helpers.
- Caller-provided locking; the header explicitly says concurrent access is not internally synchronized.

## Integration Points
- Embedded in `binder_proc` as `dmap` via `binder_internal.h` for binder reference descriptor allocation.
- Designed around Binder’s willingness to drop locks while allocating a replacement bitmap, then revalidate state on reentry.

## Risks
- The helper intentionally trades simplicity for lock-aware resize semantics; callers must honor the revalidation contract or they may install outdated maps.
- `dbitmap_grow()` disables the bitmap entirely on ENOMEM so Binder falls back to slow descriptor lookup. That is safe but changes performance behavior substantially.
- Shrink heuristics are quarter-full based, which is efficient but may oscillate if descriptor usage hovers near thresholds.

## Test/Build Signals
- There are no dedicated tests in the listed files.
- The header comments document the intended failure mode: falling back to slow descriptor lookup when dynamic bitmap growth cannot proceed.
