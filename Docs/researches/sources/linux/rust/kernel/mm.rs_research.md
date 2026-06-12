# Research: sources/linux/rust/kernel/mm.rs

## Purpose
This file wraps Linux `struct mm_struct` and its read-side address-space locking in Rust types. It separates generic `mmgrab` lifetime ownership from `mmget` ownership where `mm_users` is known to be non-zero.

## Important APIs/data structures
`Mm` is a transparent wrapper for `mm_struct` refcounted by `mmgrab`/`mmdrop`. `MmWithUser` wraps `Mm` with the stronger invariant that `mm_users` is non-zero and is refcounted by `mmget`/`mmput`. `MmapReadGuard` owns the mmap read lock. `VmaReadGuard` owns a per-VMA read lock when `CONFIG_PER_VMA_LOCK` is enabled. `ARef` integrates these wrappers with kernel refcounted ownership.

## Control flow
`Mm::mmget_not_zero` calls the C helper and, on success, builds an `ARef<MmWithUser>`. `MmWithUser::lock_vma_under_rcu` attempts an optimistic per-VMA lock and returns a guard if it succeeds. `mmap_read_lock` and `mmap_read_trylock` return `MmapReadGuard`, whose drop unlocks. `MmapReadGuard::vma_lookup` returns a `VmaRef` tied to the guard lifetime.

## Dependencies
The file depends on `bindings::{mmgrab, mmdrop, mmget, mmput, mmget_not_zero, mmap_read_lock, mmap_read_unlock, mmap_read_trylock, vma_lookup, lock_vma_under_rcu, vma_end_read}`, `sync::aref`, `types::NotThreadSafe`, and the `mm::virt` module.

## Integration points
Other Rust code can safely access VMAs by first proving `mm_users` is non-zero, then acquiring either a per-VMA read guard or the mmap read lock. `mmput_async.rs` extends this module under `CONFIG_MMU` by adding async drop behavior for `MmWithUser`.

## Risks
`MmapReadGuard` and `VmaReadGuard` are not thread-safe because their unlock functions must run on the same thread as lock acquisition. `Mm::from_raw` and `MmWithUser::from_raw` are unsafe and require callers to guarantee pointer validity and, for `MmWithUser`, non-zero users.

## Test/build signals
There are no local tests. Build signals are cfg coverage for `CONFIG_PER_VMA_LOCK` and `CONFIG_MMU`, correct refcount trait implementations for `ARef`, and downstream compilation of VMA lookup code against `virt::VmaRef`.
