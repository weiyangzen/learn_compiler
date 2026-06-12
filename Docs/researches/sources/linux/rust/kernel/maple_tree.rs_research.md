# Research: sources/linux/rust/kernel/maple_tree.rs

## Purpose
This file wraps Linux maple trees for Rust-owned values. It supports non-overlapping range insertion, erasure, locked lookup, iteration through `ma_state`, and allocation-tree range placement.

## Important APIs/data structures
`MapleTree<T>` owns a `bindings::maple_tree` whose stored entries are foreign-owned `T` values. `MapleTreeAlloc<T>` is a transparent wrapper initialized with `MT_FLAGS_ALLOC_RANGE`. `MapleGuard<'_, T>` owns the tree spinlock. `MaState<'_, T>` wraps `bindings::ma_state` for iteration. `InsertError`, `InsertErrorKind`, `AllocError`, and `AllocErrorKind` preserve the value on insertion failure and classify kernel errors.

## Control flow
`new` initializes a pinned maple tree with `mt_init_flags`. `insert_range` converts Rust ranges into inclusive maple ranges, transfers `T` into a foreign pointer, calls `mtree_insert_range`, and takes the value back on failure. `erase` calls `mtree_erase` and converts the returned pointer into owned `T`. `lock` takes the tree spinlock and returns a guard that unlocks on drop. Drop optionally walks the tree with `mas_find` to free entries, then calls `mtree_destroy`.

## Dependencies
The implementation depends on maple tree C bindings, spinlock bindings, `ForeignOwnable`, `Opaque`, `alloc::Flags`, `error::to_result`, RCU guard support during destructor iteration, and Rust `RangeBounds`.

## Integration points
Kernel Rust code can store `KBox`, `Arc`, or any `ForeignOwnable` value in kernel maple trees. `MapleGuard::load` returns a borrowed mutable view tied to the lock lifetime, allowing callers to clone/refcount values before dropping the lock.

## Risks
The destructor frees Rust values without removing them from the tree, so it must be impossible for users to observe the tree during drop. Range conversion must reject empty or underflowing ranges. Borrowed entries are only valid while the lock or `MaState` borrow remains active.

## Test/build signals
Doctests cover insertion, overlap errors, erasure, locked lookup with refcount handoff, iteration, and allocation-tree placement. Build signals include availability of maple tree bindings, lockdep-compatible RCU guard use, and correct `ForeignOwnable` conversions.
