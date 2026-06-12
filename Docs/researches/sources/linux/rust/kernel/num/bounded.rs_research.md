# Research: sources/linux/rust/kernel/num/bounded.rs

## Purpose

This file implements `Bounded<T, const N: u32>`, a transparent integer wrapper whose value is guaranteed to fit in `N` representation bits of the backing integer type `T`. It is aimed at bitfield-like code where Rust types are wider than the logical hardware or protocol field and callers need compile-time or runtime proof that a value fits.

## Important APIs/Data Structures

The core type is `Bounded<T, N>`, constrained by `kernel::num::Integer`. Its invariants are that `N != 0`, `N <= T::BITS`, and the stored value fits in `N` bits. The `new::<VALUE>()` constructors are generated for primitive signed and unsigned integer types and validate constant values with `const_assert!`. `try_new`, `from_expr`, `get`, `extend`, `try_shrink`, `cast`, `shr`, and `shl` cover runtime construction, compile-time optimized expressions, extraction, resizing, type conversion, and bit shifts.

`TryIntoBounded<T, N>` provides fallible conversion into a bounded value without conflicting with standard `TryInto`. Local marker traits `AtLeastXBits` and `FitsInXBits`, populated by macros, drive infallible `From` conversions between primitives and `Bounded` values when bit width and signedness are statically compatible. Boolean conversions are special-cased for one-bit values.

## Control Flow

Construction funnels through the private unsafe `__new`, which enforces the structural const assertions and relies on callers to prove the value-range invariant. `new` proves it through `fits_within!` in const context; `try_new` proves it at runtime; `from_expr` asks `build_assert!` to prove a simple expression after optimization. `Deref` rechecks the invariant and uses `unreachable_unchecked` to give the optimizer range information.

Operations intentionally return the backing integer type rather than another `Bounded`, because arithmetic can overflow or widen beyond the original bit bound. Resize and cast methods only rebuild `Bounded` values when static or runtime checks preserve the invariant.

## Dependencies

The module depends on `kernel::num::Integer`, `Zeroable`, `build_assert!`, `const_assert!`, `core::fmt`, comparison traits, and arithmetic traits. It does not call into C bindings.

## Integration Points

Consumers can use `Bounded` in low-level Rust kernel code to encode field widths in type signatures. Its `Deref`, formatting, comparison, arithmetic, and conversion impls make it usable with normal integer code while retaining construction-time proof.

## Risks

The main soundness risk is any future unsafe construction path that bypasses `fits_within`. `Deref` uses `unreachable_unchecked`, so violating the invariant becomes immediate undefined behavior. `from_expr` depends on compiler optimization proving the predicate and should stay limited to simple expressions. Shift methods depend on const generic arithmetic assertions and do not independently check runtime shift validity beyond type-level constraints.

## Test/Build Signals

The file has extensive rustdoc examples covering signed and unsigned bounds, conversion success/failure, arithmetic, bool conversion, shrinking, and shift behavior. Build failures from `const_assert!` and `build_assert!` are intentional validation signals. No standalone KUnit test appears in this file.
