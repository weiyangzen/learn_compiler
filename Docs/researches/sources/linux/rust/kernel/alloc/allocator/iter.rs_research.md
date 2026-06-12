# Research: sources/linux/rust/kernel/alloc/allocator/iter.rs

## Purpose
This module implements page iteration for vmalloc-backed Rust allocations. It lets higher-level code view each virtually mapped page of a `Vmalloc` allocation as a borrowed kernel page.

## Important APIs/Data Structures
`VmallocPageIter<'a>` stores a non-null base pointer, total byte size, current page index, and `PhantomData<page::BorrowedPage<'a>>`. It implements `Iterator<Item = page::BorrowedPage<'a>>` and exposes `new()`, `size()`, and `page_count()`.

## Control Flow
`next()` computes the byte offset as `index * PAGE_SIZE`, stops once the offset reaches `size`, increments the index, computes the page-aligned pointer, and calls `Vmalloc::to_page()` to obtain a borrowed page. `size_hint()` reports the exact remaining page count.

## Dependencies
It depends on `super::Vmalloc`, `crate::page`, `core::ptr::NonNull`, and `core::marker::PhantomData`.

## Integration Points
`kbox.rs` uses this iterator to implement `AsPageIter` for `VBox<T>`. Vmalloc-backed buffers can then be passed to page-oriented routines while preserving Rust lifetime tracking.

## Risks
`new()` is unsafe because `buf` must be page-aligned, point into a valid vmalloc allocation, and remain valid for lifetime `'a`. Incorrect `size` can skip pages or expose pages beyond the allocation. The offset calculation uses `checked_mul()` and ends iteration on overflow, which avoids wraparound.

## Test/Build Signals
Signals are compiler checks for the iterator implementation and runtime behavior through `VBox` page iteration examples/tests in `kbox.rs`. Edge cases include zero-sized allocations and non-page-multiple sizes, where `page_count()` uses `div_ceil(PAGE_SIZE)`.
