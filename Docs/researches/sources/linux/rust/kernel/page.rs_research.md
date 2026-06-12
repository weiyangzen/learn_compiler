# Research: sources/linux/rust/kernel/page.rs

## Purpose

This file provides Rust ownership and borrowing abstractions around kernel pages. It exposes page-size constants, page-alignment helpers, an owning `Page`, a non-owning `BorrowedPage`, and raw byte operations over locally mapped pages.

## Important APIs/Data Structures

`PAGE_SHIFT`, `PAGE_SIZE`, and `PAGE_MASK` mirror kernel bindings. `page_align` rounds an address up to a page boundary and returns `None` on overflow.

`BorrowedPage<'a>` wraps a `ManuallyDrop<Page>` plus lifetime marker, allowing code to use `Page` methods without freeing a page owned elsewhere. `AsPageIter` abstracts types that can iterate borrowed pages.

`Page` stores a non-null `bindings::page` pointer and owns the allocation. It provides `alloc_page`, `as_ptr`, `nid`, `read_raw`, `write_raw`, `fill_zero_raw`, and `copy_from_user_slice_raw`; drop frees the page with `__free_pages`.

## Control Flow

`Page::alloc_page` calls `alloc_pages(flags, 0)`, checks for null, and transfers ownership into the Rust wrapper. Raw memory operations enter through `with_pointer_into_page`, which checks `offset + len <= PAGE_SIZE`, maps the page with `kmap_local_page`, computes the in-page pointer, runs a closure, and unmaps with `kunmap_local` before returning. The public raw methods then perform `copy_nonoverlapping`, `write_bytes`, or `UserSliceReader::read_raw` inside that checked mapping.

## Dependencies

This file depends on `alloc::{AllocError, Flags}`, `bindings` page allocation and kmap APIs, `error::code::EINVAL`, `UserSliceReader`, `NonNull`, `ManuallyDrop`, and core pointer operations.

## Integration Points

`BorrowedPage` is designed for allocators such as `Vmalloc`/`VBox` that can expose underlying pages without transferring ownership. `copy_from_user_slice_raw` integrates with uaccess readers. `AsPageIter` gives other memory abstractions a common page iteration surface.

## Risks

The raw read/write/fill methods are unsafe because callers must avoid data races, use initialized memory appropriately, and pass valid source/destination pointers. Local kmap pointers are only valid during the closure and may be task-local. `BorrowedPage::from_raw` must not outlive the real owner. `Page` is `Send` and `Sync`, so callers must still synchronize concurrent byte access to the same page.

## Test/Build Signals

Rustdoc examples cover `page_align`, allocation, borrowed pages from vmalloc memory, and zero filling. Error paths return `AllocError` for allocation failure and `EINVAL` for out-of-page ranges. No local KUnit tests appear.
