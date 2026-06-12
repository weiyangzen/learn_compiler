# Research: sources/linux/drivers/android/binder/range_alloc/mod.rs

## Purpose
This file defines the public Binder range-allocation abstraction used for process mmap buffers. It wraps two concrete implementations, manages transitions between empty, array, and tree states, and standardizes reservation/commit/abort semantics plus allocator-side preallocation requests.

## Important APIs/Data Structures
- `DescriptorState<T>`: either `Reserved(Reservation)` or `Allocated(Allocation<T>)`.
- `Reservation` and `Allocation<T>`: carry debug ID, oneway flag, pid, and optional payload.
- `FreedRange`: page-index interval that became completely unused after an abort.
- `RangeAllocator<T>` with `Impl::{Empty, Array, Tree}`.
- `ReserveNewArgs<T>`, `ReserveNew<T>`, `ReserveNewSuccess<T>`, `ReserveNewNeedAlloc<T>`: protocol for retryable allocations that may require caller-side memory reservation outside locks.
- `TREE_THRESHOLD`: upgrade point from vector to RB-tree representation.

## Control Flow
`RangeAllocator::new` starts in `Impl::Empty`. The first `reserve_new` either constructs an `ArrayRangeAllocator` using caller-supplied `EmptyArrayAlloc` or returns `NeedAlloc` asking the caller to prepare that allocation. Once the array reaches capacity, `reserve_new` may request `FromArrayAllocs`, convert the existing array into a `TreeRangeAllocator`, and retry. Tree reservations can similarly return `NeedAlloc` if per-insertion node reservations are missing.

Abort, commit, reserve-existing, debug-print, and take-for-each operations dispatch to the current representation and collapse back to `Impl::Empty` once a tree becomes empty. This keeps buffer bookkeeping generic while still honoring lock-friendly preallocation requirements.

## Dependencies
- Wraps `array.rs` and `tree.rs`.
- Used by `Process::Mapping` in `process.rs`.
- Depends on page size constants for `FreedRange`.

## Integration Points
- The retryable `NeedAlloc` path is consumed directly in `Process::buffer_alloc`, letting Binder allocate kernel memory outside the main process lock and retry without partial state changes.
- `FreedRange` values are passed upward to page-range reclamation logic.
- Debug output feeds Binder state dumps.

## Risks
- Representation switching must preserve all live ranges and async-space accounting; bugs would corrupt transaction buffers.
- The retry protocol assumes callers loop correctly after `NeedAlloc`; misuse would look like spurious ENOSPC or dropped reservations.
- `TREE_THRESHOLD` is a policy knob with both memory and runtime tradeoffs.

## Test/Build Signals
- Build signals are successful compilation of both concrete allocators and `Process::buffer_alloc` loop logic.
- Runtime regression targets are empty->array->tree promotion, tree->empty collapse, and preservation of payload/debug metadata across `reserve_existing` / `reservation_commit` cycles.
