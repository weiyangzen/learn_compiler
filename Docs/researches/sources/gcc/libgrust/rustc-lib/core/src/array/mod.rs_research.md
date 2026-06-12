# Research: sources/gcc/libgrust/rustc-lib/core/src/array/mod.rs

## Purpose
This module provides core functionality for fixed-size arrays: conversion helpers, borrowing traits, comparisons, defaults, owned iteration re-export, and inherent array methods such as `map`, `as_slice`, and `as_mut_slice`.

## Important APIs/Data Structures
- `from_ref` / `from_mut` reinterpret `&T` and `&mut T` as length-1 arrays without copying.
- `FixedSizeArray<T>` is an unsafe marker-style trait used to abstract over true fixed-size array layouts.
- `TryFromSliceError` is the failure type for slice-to-array conversions.
- Trait impls cover `AsRef`, `AsMut`, `Borrow`, `BorrowMut`, `TryFrom`, `Hash`, `Debug`, `IntoIterator` for references, `PartialEq`, `Eq`, `PartialOrd`, `Ord`, and a macro-generated `Default` set up to length 32.
- The inherent `[T; N]` impl adds `map`, `as_slice`, and `as_mut_slice`.

## Control Flow
- Slice-to-array reference conversions first check `slice.len() == N`; on success they cast the slice pointer to `*[T; N]`, otherwise they return `TryFromSliceError`.
- Owned `TryFrom<&[T]> for [T; N]` delegates through the shared-reference conversion and copies the resulting array when `T: Copy`.
- Array comparisons and ordering are forwarded to slice comparisons, so behavior is lexicographic and consistent with slices.
- `map` uses `IntoIter::new(self)` and a temporary `[MaybeUninit<U>; N]`; a local `Guard` drops only initialized outputs if `f` panics partway through.

## Dependencies
- The module depends on `borrow`, `cmp::Ordering`, `convert::{Infallible, TryFrom}`, `hash`, `fmt`, `marker::Unsize`, and slice iterators.
- It imports the sibling `iter` module and re-exports `IntoIter`.

## Integration Points
- This file is where arrays participate in the rest of `core` trait ecosystems: borrowing, hashing, formatting, equality, ordering, and iteration.
- `map` depends directly on `array::iter::IntoIter`, so the array value-iteration machinery and array transformation machinery are tightly coupled.
- The `#[lang = "array"]` inherent impl means parts of the compiler and standard library treat this module as the primitive array behavior definition.

## Risks
- The unsafe casts in `from_ref`, `from_mut`, and slice-to-array conversions assume exact layout compatibility and correct length checks.
- `FixedSizeArray` is unsafe specifically because downstream users may rely on fixed-size memory layout; accidental non-array impls would break soundness.
- `map` must coordinate initialization tracking correctly or it could leak initialized outputs or drop uninitialized memory after a panic.
- The macro-based `Default` implementation is intentionally limited to length 32 because the zero-length special case cannot yet be expressed cleanly with const generics alone.

## Test/Build Signals
- Stable trait impls dominate the file, while newer APIs like `IntoIter`, `from_ref`/`from_mut`, `map`, and array methods remain feature-gated.
- Error reporting is intentionally minimal (`TryFromSliceError(())` with a fixed description), indicating this is a low-level contract surface rather than a diagnostics-heavy API.
- Numerous doctests on conversions and `map` provide embedded usage coverage for the most failure-prone public entry points.
