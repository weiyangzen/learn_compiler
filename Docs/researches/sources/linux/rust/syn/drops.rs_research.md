# Research: sources/linux/rust/syn/drops.rs

## Purpose

This file defines a small internal wrapper for values that are known not to require drop glue. It lets Syn store certain iterator-like values behind `ManuallyDrop` while enforcing a local marker trait for supported trivial-drop types.

## Important APIs and Data Structures

- `NoDrop<T: ?Sized>(ManuallyDrop<T>)` is a transparent wrapper around `ManuallyDrop`.
- `NoDrop::new` accepts only `T: TrivialDrop`, preventing accidental wrapping of values with meaningful destructors.
- `Deref` and `DerefMut` expose the wrapped value for normal read and mutable access.
- `TrivialDrop` is a private marker trait implemented for selected standard iterator types.

## Control Flow

Construction flows through `NoDrop::new`, which wraps the provided value without adding runtime behavior. Access flows through the standard deref implementations. There is no explicit destructor, so the wrapped value is intentionally not dropped through `ManuallyDrop`.

## Dependencies

The module depends on `std::mem::ManuallyDrop`, iterator types from `std::iter`, slice iterators, option reference iterators, and deref traits. It has no dependencies on other Syn modules.

## Integration Points

This is internal infrastructure for places in Syn that need to avoid drop behavior for known trivial iterator state. The marker trait keeps the allowed surface narrow and makes additions explicit.

## Risks

The safety model depends on `TrivialDrop` only being implemented for types that genuinely do not need drop glue. Adding an implementation for a type with ownership or destructor behavior would leak or skip cleanup. Because `NoDrop` dereferences transparently, misuse may look ordinary at call sites.

## Test and Build Signals

The file includes `test_needs_drop`, which verifies that a custom `NeedsDrop` type requires drop glue while all listed `TrivialDrop` implementors do not. Any new `TrivialDrop` implementation should extend this test. Standard unit-test execution for the crate is the main signal.
