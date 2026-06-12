# Research: sources/linux/rust/kernel/alloc/kvec.rs

## Purpose

This file implements the kernel Rust `Vec<T, A>` abstraction: a contiguous, growable array backed by kernel allocators rather than the standard library allocator. It provides the `KVec`, `VVec`, and `KVVec` aliases, a `kvec!` construction macro, ownership-preserving raw-parts APIs, slice-like trait implementations, consuming iterators, and KUnit coverage for retain and `KVVec::shrink_to`.

## Important APIs/data structures

- `Vec<T, A: Allocator>` stores `ptr: NonNull<T>`, `layout: ArrayLayout<T>`, `len`, and allocator type marker. Its invariants require allocator/layout consistency, initialized elements in `0..len`, and a dangling pointer plus zero layout for zero-sized types.
- `KVec<T>`, `VVec<T>`, and `KVVec<T>` specialize `Vec` for `Kmalloc`, `Vmalloc`, and `KVmalloc`.
- `kvec!` creates empty vectors, repeated elements via `from_elem`, or boxed arrays converted to `KVec`.
- Core mutating APIs include `push`, `push_within_capacity`, `insert_within_capacity`, `pop`, `remove`, `reserve`, `truncate`, `clear`, `drain_all`, `retain`, `extend_with`, `extend_from_slice`, `from_elem`, and `resize`.
- Raw ownership APIs are `unsafe from_raw_parts` and `into_raw_parts`.
- `KVVec::shrink_to` is a KVmalloc-specific shrinking path that handles kmalloc and vmalloc-backed allocations differently.
- `IntoIter<T, A>` owns the backing allocation while yielding moved-out elements; `DrainAll<'_, T>` moves all elements while leaving vector allocation intact.

## Control flow

Construction starts with `new`, which creates a dangling, zero-capacity vector. Allocation growth routes through `reserve`: it checks spare capacity, rejects ZST growth, computes a max of double capacity and exact need, validates `ArrayLayout`, and calls `A::realloc`. Insert/remove operations manually move initialized elements with `ptr::copy`/`ptr::read`, then adjust length with `inc_len`/`dec_len`.

Drop first drops the initialized slice and then frees the allocation through the allocator type. `into_iter` suppresses vector drop, transfers raw parts into `IntoIter`, and the iterator drops remaining elements plus allocation if not fully consumed. `IntoIter::collect` can compact already-advanced iterators back into the front of the same buffer and attempts a shrink through `A::realloc`.

`KVVec::shrink_to` computes a target capacity bounded by length and the requested minimum. For non-vmalloc KVmalloc allocations it delegates to `KVmalloc::realloc`; for vmalloc allocations it only shrinks when at least one page would be freed, deep-copies live elements into a fresh allocation, and frees the old one.

## Dependencies

The implementation depends on the local allocator traits and types (`Allocator`, `Kmalloc`, `Vmalloc`, `KVmalloc`, `AllocError`, `Flags`, `NumaNode`, `Box`), `ArrayLayout`, page APIs (`AsPageIter`, `PAGE_SIZE`), formatting, and Rust core primitives for pointer arithmetic, slices, `MaybeUninit`, indexing, borrowing, and `ManuallyDrop`. It calls `bindings::is_vmalloc_addr` in the KVmalloc shrinking path and uses `macros::kunit_tests` for in-file tests.

## Integration points

`Vec` is a foundational allocation container for Rust kernel code. It integrates with kernel allocator flags on growth, with page iteration for `VVec`, with slice APIs through `Deref`, `Borrow`, indexing, equality, and iterators, and with `Box<[T; N], A>` through `From`. Error types are re-exported from `alloc/kvec/errors.rs`, so callers can preserve rejected elements on capacity-sensitive operations.

## Risks

Most behavioral risk is in unsafe ownership and pointer movement. A wrong `from_raw_parts` caller can mismatch allocator/layout or provide uninitialized elements. `reserve` and `shrink_to` rely on `ArrayLayout` to prevent overflow and `isize::MAX` violations. `KVVec::shrink_to` uses `ptr::copy_nonoverlapping` to move initialized elements without running element moves; this is correct only because the old allocation is freed without dropping copied elements again and the new vector continues owning them. `IntoIter::collect` must keep capacity, layout, and current pointer consistent after partial iteration. ZST handling is special because user-visible capacity is `usize::MAX` while stored layout remains empty.

## Test/build signals

The file includes `#[macros::kunit_tests(rust_kvec)]` tests for exhaustive small `retain` patterns and several `KVVec::shrink_to` cases: page-releasing shrink, empty shrink to zero, no-op when minimum exceeds current capacity, and respecting `min_capacity`. The doc examples exercise construction, push, remove, raw parts, reserve, truncate, drain, retain, extending, resizing, equality, iteration, and `VVec` page iteration. Build signals include heavy use of unsafe invariants and allocator trait contracts rather than a standalone userspace test target.
