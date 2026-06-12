# Research: sources/linux/rust/kernel/id_pool.rs

## Purpose
This file implements a dynamic ID allocator backed by `BitmapVec`. It is designed for callers that need to find, acquire, release, grow, and shrink ID capacity while controlling when backing allocations happen, including cases where a lock must be dropped before allocating.

## Important APIs and Data Structures
- `pub struct IdPool { map: BitmapVec }` owns the bitmap of used IDs.
- `pub struct ReallocRequest { num_ids }` describes a target capacity.
- `pub struct PoolResizer { new: BitmapVec }` owns a preallocated replacement bitmap.
- `IdPool::new` uses inline bitmap storage.
- `IdPool::with_capacity` allocates capacity at least `BitmapVec::MAX_INLINE_LEN`.
- `capacity`, `find_unused_id`, and `release_id` are the main allocation APIs.
- `grow_request`/`grow` and `shrink_request`/`shrink` implement two-phase resizing.
- `pub struct UnusedId<'pool>` represents a found-but-not-yet-acquired ID and sets the bit on `acquire`.

## Control Flow
ID allocation calls `find_unused_id`, which finds the next zero bit and returns an `UnusedId` borrowing the pool mutably. Calling `acquire` sets the bit and returns the ID. If no bit is free, callers request a grow, allocate the new bitmap outside any critical section, then call `grow`, which revalidates that growth is still needed. Shrink follows the same pattern: request based on last set bit, allocate a smaller map, then revalidate and copy current bits before swapping.

## Dependencies
The file depends on `crate::bitmap::BitmapVec` and allocation `Flags`/`AllocError`. It relies on `BitmapVec::MAX_INLINE_LEN`, `MAX_LEN`, `new`, `new_inline`, `next_zero_bit`, `last_bit`, `set_bit`, `clear_bit`, and `copy_and_extend`.

## Integration Points
Subsystems that need compact numeric IDs can embed `IdPool`, often behind a lock. The two-phase resize API is designed to integrate with spinlocks or other contexts where memory allocation may need to happen after releasing the lock.

## Risks
`release_id` does not bounds-check visibly in this file; it delegates to `BitmapVec::clear_bit` behavior. Forgetting to call `UnusedId::acquire` leaves the ID free. Concurrent users must provide external synchronization; the mutable borrow API prevents ordinary Rust aliasing but not misuse through unsafe/shared wrappers. Shrink logic intentionally may do nothing if the pool changed between request and commit.

## Test/Build Signals
Doctests cover basic allocation/release/grow and a lock-dropping grow pattern. Build signals include correct `BitmapVec` API behavior and capacity limit enforcement through `grow_request`.
