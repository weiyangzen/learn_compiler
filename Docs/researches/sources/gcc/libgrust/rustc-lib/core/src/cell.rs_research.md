# Research: sources/gcc/libgrust/rustc-lib/core/src/cell.rs

## Purpose
This module is the core interior-mutability implementation in `libcore`. It defines `Cell<T>` for copy/move-based interior mutation, `RefCell<T>` for dynamically checked borrow rules, and `UnsafeCell<T>` as the primitive escape hatch that makes all safe interior-mutability abstractions possible.

## Important APIs/Data Structures
- `Cell<T>` wraps `UnsafeCell<T>` and offers `new`, `set`, `swap`, `replace`, `into_inner`, `get` for `Copy`, `update`, `as_ptr`, `get_mut`, `from_mut`, `take`, and `as_slice_of_cells`.
- `RefCell<T>` stores `borrow: Cell<BorrowFlag>` plus `value: UnsafeCell<T>`, with APIs for `borrow`, `try_borrow`, `borrow_mut`, `try_borrow_mut`, `replace`, `replace_with`, `swap`, `as_ptr`, `get_mut`, `undo_leak`, `try_borrow_unguarded`, and `take`.
- Borrow-state helpers are `BorrowFlag`, `UNUSED`, `is_reading`, `is_writing`, `BorrowRef`, and `BorrowRefMut`.
- Guard types `Ref<'b, T>` and `RefMut<'b, T>` implement `Deref`/`DerefMut` and provide `map`, `map_split`, `clone` or manual clone-like behavior, and `leak`.
- `UnsafeCell<T>` exposes `new`, `into_inner`, `get`, unstable `get_mut`, and unstable `raw_get`.

## Control Flow
- `Cell` methods mostly operate by temporarily obtaining raw mutable access from the inner `UnsafeCell`; `set` is implemented via `replace`, and `swap` short-circuits self-swaps before raw `ptr::swap`.
- `RefCell::borrow` / `try_borrow` acquire a `BorrowRef`, which increments the borrow flag if it remains positive; mutable borrows fail while the flag is negative.
- `RefCell::borrow_mut` / `try_borrow_mut` acquire a `BorrowRefMut`, which only succeeds when the flag is exactly `UNUSED`, then decrements it to a negative writer state.
- Dropping `BorrowRef` decrements the positive read count; dropping `BorrowRefMut` increments the negative write count back toward zero.
- `Ref::map_split` and `RefMut::map_split` intentionally clone the underlying borrow token so distinct projected views share the same borrow lifetime accounting.
- `undo_leak` forcibly resets the borrow flag to `UNUSED`, but only behind `&mut self`, which statically proves exclusivity.
- `UnsafeCell::get` and `raw_get` are pure pointer reinterprets; all higher-level safety comes from external invariants.

## Dependencies
- The module depends on `cmp::Ordering`, `fmt`, `marker::Unsize`, `mem`, `ops::{CoerceUnsized, Deref, DerefMut}`, and `ptr`.
- `Cell` and `RefCell` are layered directly on `UnsafeCell`, so `UnsafeCell` is the fundamental dependency inside the file itself.

## Integration Points
- This file is foundational for many safe abstractions in the standard library that need mutation through shared references.
- `Cell`, `RefCell`, and `UnsafeCell` all implement `!Sync`, which coordinates with Rust’s thread-safety model elsewhere in `core`.
- Projection helpers (`map`, `map_split`, `leak`) make the borrow guards usable in container and view-oriented APIs without re-borrowing the entire cell.
- The `#[lang = "unsafe_cell"]` annotation marks `UnsafeCell` as a compiler-recognized primitive.

## Risks
- `RefCell` soundness depends on borrow-flag transitions staying exact; overflow and underflow are explicitly considered because leaked guards via `mem::forget` can prevent the counter from returning to zero.
- `try_borrow_unguarded` is unsafe because it returns `&T` without touching the borrow flag, so later mutable access can create UB if the caller is careless.
- `RefMut::map_split` is only valid for nonoverlapping projections; the internal `BorrowRefMut::clone` exists solely for that specialized case.
- `UnsafeCell::get` and `raw_get` expose raw mutable pointers with minimal guardrails; misuse immediately escapes Rust’s aliasing rules.
- Several convenience trait impls on `RefCell` (`Clone`, comparisons, ordering) can panic if the cell is currently borrowed.

## Test/Build Signals
- Most of the module is stable and heavily documented, but several escape-hatch APIs remain unstable: `cell_update`, `cell_leak`, `refcell_take`, `unsafe_cell_get_mut`, and `unsafe_cell_raw_get`.
- `track_caller` on panicing borrow operations and replacement helpers shows that caller diagnostics matter for runtime borrow failures.
- The file contains many doctest examples, including `should_panic` cases for illegal borrow combinations, which are strong behavioral signals for expected runtime enforcement.
