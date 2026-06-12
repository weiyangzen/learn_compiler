# Research: sources/linux/rust/kernel/alloc/layout.rs

## Purpose

This file provides `ArrayLayout<T>`, a small wrapper around array allocation sizing that tracks element count and enforces the kernel/Rust allocation invariant that total allocation size must not exceed `isize::MAX`.

## Important APIs/data structures

- `LayoutError` marks failure to construct a valid array layout.
- `ArrayLayout<T>` stores `len: usize` plus a phantom type marker and is `Copy`/`Clone`.
- `ArrayLayout::empty()` constructs `[T; 0]`.
- `ArrayLayout::new(len)` checks `len * size_of::<T>()` for overflow and `isize::MAX`.
- `unsafe ArrayLayout::new_unchecked(len)` skips checks for callers that already proved the invariant.
- `len`, `is_empty`, and `size` expose element count and byte size.
- `From<ArrayLayout<T>> for core::alloc::Layout` converts through `Layout::array::<T>` and uses `unwrap_unchecked` based on the stored invariant.

## Control flow

Safe construction validates multiplication with `checked_mul` and rejects sizes above `isize::MAX`. Once constructed, conversion to `Layout` is infallible by invariant. The unchecked constructor is used by allocation code paths that derive a capacity from an already valid existing allocation.

## Dependencies

The file uses `core::alloc::Layout` and `core::marker::PhantomData`. It is consumed by `alloc/kvec.rs` for vector allocation, reallocation, raw-parts reconstruction, iterator buffer ownership, and shrinking.

## Integration points

`ArrayLayout` is the bridge between element counts and byte-oriented allocator APIs. It lets containers carry capacity as elements while still passing a standard `Layout` to allocator implementations.

## Risks

Incorrect use of `new_unchecked` can violate `Layout` and pointer arithmetic assumptions. `size()` multiplies without rechecking, so it is safe only because the type invariant already bounds the product. Zero-sized types need special handling in callers because an `ArrayLayout` with any length would have size zero; `kvec.rs` instead stores empty layout and reports virtual capacity separately.

## Test/build signals

The doc example validates successful creation and failure for overflow or `isize::MAX` excess. No local KUnit tests are defined in this file.
