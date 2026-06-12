# Research: sources/gcc/libgrust/rustc-lib/core/tests/cell.rs

## Purpose
This file is a broad regression suite for `Cell`, `RefCell`, `Ref`, `RefMut`, and `UnsafeCell`. It checks interior mutability semantics, borrow-flag correctness, mapping/splitting of borrows, formatting, unsized coercions, swap/replace panic conditions, and const usability.

## Important APIs/data structures
- `core::cell::{Cell, RefCell, Ref, RefMut, UnsafeCell}`.
- `Cell` methods: `new`, `get`, `set`, `update`, `replace`, `into_inner`, `as_ptr`.
- `RefCell` methods: `borrow`, `borrow_mut`, `try_borrow`, `try_borrow_mut`, `swap`, `replace`, `as_ptr`, `into_inner`.
- `Ref::clone`, `Ref::map`, `Ref::map_split`, `RefMut::map`, `RefMut::map_split`.
- Local helper structs for accessor patterns and custom `Clone` panic detection.

## Control flow
- Early tests validate simple `Cell` value replacement, formatting, and update semantics.
- A large group of tests exercises `RefCell` borrow-state transitions, ensuring immutable and mutable borrows block each other correctly and release flags when guards drop.
- Mapping and split-borrow tests confirm derived `Ref`/`RefMut` guards maintain correct borrow accounting.
- Pointer tests use `as_ptr` with `unsafe` dereference to confirm raw access is wired to the underlying storage.
- Later tests cover defaults, ownership extraction, unsized `UnsafeCell` and `RefCell`, coercion from `[T; N]` to `[T]`, panic-on-illegal `swap`/`replace`, formatting, and const constructions.

## Dependencies
- Depends on `core::cell`, `core::default::Default`, and `std::mem::drop`.
- Uses `unsafe` for raw-pointer dereference and several `#[should_panic]` tests for invalid borrow paths.

## Integration points
- `Cell` and `RefCell` are foundational building blocks for single-threaded interior mutability across the standard library.
- Borrow mapping/splitting behavior is important for APIs that expose focused views into interior data without copying.
- Unsized coercion coverage supports ergonomics when storing DST-like slices behind `RefCell`/`UnsafeCell`.

## Risks
- Borrow-flag correctness is subtle; bugs can cause soundness issues or spurious panics.
- Raw-pointer tests demonstrate escape hatches that bypass borrow checks, so misuse elsewhere can invalidate `RefCell`’s dynamic guarantees.
- The `cell_does_not_clone` test highlights that even seemingly harmless `Cell` operations must not invoke user `Clone` code unexpectedly.

## Test/build signals
- Strong comprehensive signal for interior-mutability semantics and edge cases.
- `#[should_panic]` tests enforce dynamic borrow violations remain fail-fast.
- Const constructions at the bottom indicate `Cell`, `RefCell`, and `UnsafeCell` support compile-time creation and `into_inner`.
