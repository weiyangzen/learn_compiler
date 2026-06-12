# Research: sources/gcc/libgrust/rustc-lib/core/src/mem/mod.rs

## Purpose
`mem/mod.rs` is the central `core::mem` module. It re-exports memory wrappers and exposes the standard low-level operations for layout queries, controlled initialization, swapping/replacement, explicit forgetting/dropping, and enum discriminant introspection.

## Important APIs/Data Structures
- Re-exports: `ManuallyDrop`, `MaybeUninit`, `intrinsics::transmute`.
- Leak/drop control: `forget`, `forget_unsized`, `drop`.
- Layout queries: `size_of`, `size_of_val`, `size_of_val_raw`, `min_align_of`, `min_align_of_val`, `align_of`, `align_of_val`, `align_of_val_raw`, `needs_drop`.
- Initialization helpers: `zeroed`, deprecated `uninitialized`.
- Move helpers: `swap`, `take`, `replace`, `transmute_copy`.
- Enum support: `Discriminant<T>`, `discriminant`, `variant_count`.

## Control Flow
- Most functions are thin wrappers over compiler intrinsics or pointer primitives.
- `forget` immediately wraps the input in `ManuallyDrop` and then drops the wrapper, intentionally skipping `T`’s destructor.
- `zeroed` and `uninitialized` perform intrinsic validity assertions before delegating through `MaybeUninit`.
- `swap` uses `ptr::swap_nonoverlapping_one`; `take` is implemented in terms of `replace`; `replace` is implemented in terms of `swap`.
- `transmute_copy` branches on alignment, using `ptr::read_unaligned` when `U` is more strictly aligned than `T`.
- `discriminant` and `variant_count` are direct intrinsic queries layered with stable wrapper types and trait impls.

## Dependencies
- Core dependencies: `clone`, `cmp`, `fmt`, `hash`, `intrinsics`, `ptr`.
- Marker traits/types: `Copy`, `DiscriminantKind`, `Sized`.
- Internal submodules: `manually_drop`, `maybe_uninit`.

## Integration Points
- This module is a foundational dependency for nearly every unsafe abstraction in core/std.
- `MaybeUninit` and `ManuallyDrop` provide the building blocks for controlled initialization and destructor suppression.
- `Discriminant<T>` ties directly to `marker::DiscriminantKind`.
- Numeric and container code rely on `size_of`, `align_of`, `needs_drop`, `swap`, and `replace`.

## Risks
- `zeroed`, `uninitialized`, and `transmute_copy` can all produce UB if the caller violates type/layout invariants.
- `forget` intentionally leaks resources and unsafe code must assume destructors may never run.
- `size_of_val_raw` and `align_of_val_raw` require valid unsized metadata; bad vtables or lengths invalidate the query.
- `variant_count` and `discriminant` are specified as “unspecified” on non-enum inputs.

## Test/Build Signals
- Heavy use of doc tests, including `compile_fail` examples for move errors.
- Several const/feature gates appear throughout: `const_size_of_val`, `layout_for_ptr`, `variant_count`, `forget_unsized`.
- `mem_uninitialized` is explicitly deprecated in favor of `MaybeUninit`.
- This file is API surface and intrinsic glue, so correctness depends heavily on compiler/runtime tests outside the file.
