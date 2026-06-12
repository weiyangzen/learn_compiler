# Research: sources/linux/rust/kernel/bitmap.rs

## Purpose

This file provides Rust wrappers around Linux C bitmap APIs. It supports borrowed bitmaps over existing C memory through `Bitmap` and owned bitmaps through `BitmapVec`, with inline storage for small masks and heap allocation for larger masks.

## Important APIs/data structures

- `Bitmap` is an unsized transparent-style wrapper with `data: [()]`; its metadata length is the number of bits.
- `unsafe Bitmap::from_raw` and `from_raw_mut` borrow C bitmap memory for a specified bit count.
- `Bitmap::as_ptr`, `as_mut_ptr`, and `len` expose raw backing pointer and bit length.
- `BitmapVec` owns bitmap storage. It stores either inline `usize` bits or a non-null pointer returned by `bitmap_zalloc` in `BitmapRepr`.
- `BitmapVec::MAX_LEN` is `i32::MAX`; `MAX_INLINE_LEN` is `usize::BITS`.
- `BitmapVec::new_inline`, `new`, and `len` construct and inspect owned bitmaps.
- `Bitmap` operations include `set_bit`, `set_bit_atomic`, `clear_bit`, `clear_bit_atomic`, `copy_and_extend`, `last_bit`, `next_bit`, and `next_zero_bit`.

## Control flow

Borrowed construction encodes the bit count into a slice fat pointer and casts that to `Bitmap`. `BitmapVec::new` chooses inline zeroed storage for small lengths, rejects lengths above `MAX_LEN`, or allocates a zeroed C bitmap via `bitmap_zalloc`. `Deref` and `DerefMut` select the correct inline or heap pointer and borrow it as a `Bitmap`.

Mutation methods validate indices through `bitmap_assert_return!`: hardened builds panic on invalid indices, while non-hardened builds log with `pr_err!` and return. Atomic variants use the C atomic bitops through shared references; non-atomic variants require mutable access. Search methods call `_find_last_bit`, `_find_next_bit`, or `_find_next_zero_bit` and map out-of-range results to `None`.

## Dependencies

The file depends on `crate::bindings` for C bitmap functions, `crate::alloc::{AllocError, Flags}` for allocation, `NonNull`, and conditionally `pr_err`. Test code uses `macros::kunit_tests` and `GFP_KERNEL`.

## Integration points

`BitmapVec` is an owned Rust entry point for C bitmap algorithms and dereferences to `Bitmap`, so APIs can accept borrowed and owned bitmaps uniformly. Atomic operations allow shared-reference manipulation when callers obey the no-mixing atomic/non-atomic rule documented in comments.

## Risks

Safety depends on callers passing correctly sized memory to `from_raw` and `from_raw_mut`. The inline representation treats a union field as a one-word C bitmap, so layout and alignment attributes must match C expectations. Non-hardened out-of-bounds mutation silently becomes a logged no-op, which can mask logic errors. Atomic methods do not impose memory barriers and require callers to avoid racing atomic and non-atomic operations on the same bits.

## Test/build signals

The file includes `#[kunit_tests(rust_kernel_bitmap)]` tests for borrowing, one-word bitmap copy behavior, owned allocation sizes and too-large rejection, set/clear/find behavior, non-hardened out-of-bounds handling, and `copy_and_extend`. Doc examples show basic allocation and bit scanning.
