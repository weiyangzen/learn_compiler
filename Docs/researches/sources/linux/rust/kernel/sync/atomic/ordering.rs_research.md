# Research: sources/linux/rust/kernel/sync/atomic/ordering.rs

## Purpose

This file defines type-level memory ordering markers for the Rust kernel atomic API, using Linux Kernel Memory Model semantics.

## Important APIs and Data Structures

The marker structs are `Relaxed`, `Acquire`, `Release`, and `Full`. `OrderingType` is an internal enum used for dispatch. Trait `Ordering` maps each marker to an `OrderingType`; marker traits `AcquireOrRelaxed` and `ReleaseOrRelaxed` restrict load and store APIs to legal orderings.

## Control Flow

The traits are sealed so only this module can define ordering markers. Atomic methods accept zero-sized marker values and inspect `Ordering::TYPE` at compile time or after inlining to select the correct C helper. Trait bounds prevent many invalid combinations before method bodies are considered.

## Dependencies

The file is self-contained and only references LKMM documentation in comments. It is consumed by `atomic.rs`.

## Integration Points

Users pass values such as `Relaxed`, `Acquire`, `Release`, or `Full` to `Atomic` methods and raw helpers. Load APIs accept only acquire/relaxed, store APIs only release/relaxed, while exchange and compare-exchange accept all orderings.

## Risks

The semantics are LKMM semantics, not Rust standard-library atomic semantics. Misunderstanding `Full` or dependency ordering can lead to incorrect synchronization even when the type-level API compiles.

## Test and Build Signals

There are no local tests. Compile-time trait bounds throughout `atomic.rs` validate that only supported orderings can be used by each operation.
