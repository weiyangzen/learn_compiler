# Research: sources/gcc/libgrust/rustc-lib/core/src/array/iter.rs

## Purpose
This file implements the owned-by-value iterator for arrays, `IntoIter<T, N>`. Its main job is to let array elements be moved out one at a time while preserving correct drop behavior for the elements that remain.

## Important APIs/Data Structures
- `IntoIter<T, const N: usize>` stores the backing array as `[MaybeUninit<T>; N]` plus an `alive: Range<usize>` tracking which elements are still valid.
- Helper methods `as_slice` and `as_mut_slice` expose only the alive region as initialized `&[T]` / `&mut [T]`.
- Trait impls include `Iterator`, `DoubleEndedIterator`, `Drop`, `ExactSizeIterator`, `FusedIterator`, `TrustedLen`, `Clone`, and `fmt::Debug`.

## Control Flow
- `new` converts `[T; N]` into `[MaybeUninit<T>; N]` with `mem::transmute_copy`, then `mem::forget`s the original array so elements are not double-dropped.
- `next` advances `alive.start`, reads the old front element with `assume_init_read`, and treats that slot as dead.
- `next_back` mirrors that logic at `alive.end`.
- `drop` calls `drop_in_place` only on `as_mut_slice()`, so only unyielded elements are destroyed.
- `clone` allocates an uninitialized destination array and incrementally clones only alive elements, updating the alive range as each write succeeds so panic cleanup remains correct.

## Dependencies
- The iterator uses `MaybeUninit`, raw pointer helpers, `Range`, and iterator marker traits from `crate::iter`.
- Formatting support comes from `crate::fmt`.

## Integration Points
- This type is re-exported by `array/mod.rs` and used by array methods such as `[T; N]::map`.
- Its `TrustedLen` and exact-size behavior let higher-level iterator adapters optimize when they consume arrays by value.
- The type is a core building block for stabilizing full array `IntoIterator` behavior.

## Risks
- Safety depends entirely on the `alive` invariant staying synchronized with which `MaybeUninit` slots still hold valid `T` values.
- `new` uses `transmute_copy` as a const-generics workaround; if layout assumptions around `MaybeUninit<T>` ever changed, this would become invalid.
- Any incorrect access outside the alive region would touch moved-out or uninitialized memory.
- `Clone` must carefully advance `alive.end` after each write to avoid leaking or dropping uninitialized memory on panic.

## Test/Build Signals
- Construction is still `#[unstable(feature = "array_value_iter", issue = "65798")]`, while most trait impls are stable under `array_value_iter_impls`.
- The file encodes invariants in detailed comments rather than explicit asserts, indicating that correctness is mostly maintained by internal discipline and downstream tests.
- `Debug` prints only the alive slice, which is a small but useful signal that dead slots must remain inaccessible.
