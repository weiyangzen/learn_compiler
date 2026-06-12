# Research: sources/linux/rust/kernel/ptr.rs

## Purpose

This file provides pointer and address utility types for Rust kernel code. It focuses on validated power-of-two alignments, integer alignment operations, compile-time size information for sized and slice types, and re-exporting the raw-pointer projection macro.

## Important APIs/Data Structures

`Alignment` wraps `NonZero<usize>` and guarantees the value is a power of two. It offers `new::<ALIGN>()`, `new_checked`, `of::<T>`, `as_usize`, `as_nonzero`, `log2`, and `mask`.

`Alignable` is implemented for unsigned integers and provides `align_down` and overflow-checked `align_up`. `KnownSize` abstracts `size_of` for both sized types and slices by using pointer metadata. `const_align_up` is a const-compatible address align-up helper.

The module contains `pub mod projection` and re-exports `project_pointer!` as `ptr::project`.

## Control Flow

Alignment construction either fails at compile time through `const_assert!` or returns `None` at runtime. `as_nonzero` revalidates the invariant and uses `unreachable_unchecked` if it is somehow broken. Integer `align_down` converts the alignment to the integer width when possible, returning zero for alignments larger than the integer type. `align_up` aligns down first, then adds one alignment unit only when needed and representable.

## Dependencies

The file depends on `core::mem::{align_of, size_of}`, `core::num::NonZero`, and `crate::const_assert`. It delegates projection behavior to `ptr/projection.rs`.

## Integration Points

Alignment utilities are useful for MMIO, DMA, allocator, and address-range code. `KnownSize` supports projection and pointer-range reasoning for dynamically sized slices. The `ptr::project!` export is the stable user-facing path for the projection macro.

## Risks

The invariants of `Alignment` must remain intact because `as_nonzero` uses `unreachable_unchecked` to optimize. For integer types smaller than `usize`, large alignments align down to zero and may make align-up fail; this is intentional but easy to misunderstand. `KnownSize` for slices depends on valid slice metadata even if the data pointer is not dereferenced.

## Test/Build Signals

Rustdoc examples cover alignment creation, masks, log2, align-up/down, and `const_align_up`. Compile-time assertion failure is the expected signal for invalid const alignments. No local KUnit tests are present.
