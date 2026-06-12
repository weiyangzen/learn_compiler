# Research: sources/gcc/libgrust/rustc-lib/core/tests/pin.rs

## Purpose
Confirms that selected `core::pin::Pin` APIs are usable in const contexts for both shared and mutable references.

## Important APIs/data structures
- `Pin<&'static usize>` and temporary `Pin<&mut i32>` values
- `Pin::new`, `Pin::new_unchecked`, `Pin::into_inner`, `Pin::into_inner_unchecked`, `Pin::get_ref`, `Pin::into_ref`, `Pin::get_mut`, `Pin::get_unchecked_mut`

## Control flow
The single test defines several `const` values derived from a shared pointer, compares safe and unsafe construction/extraction paths, then defines and calls a `const fn pin_mut_const()` solely to exercise the mutable-reference methods in a const-capable context.

## Dependencies
- Depends only on `core::pin::Pin`.
- Uses `unsafe` for the unchecked constructors/accessors being verified.

## Integration points
- Acts as compile-time contract coverage for const stabilization of `Pin` methods.
- Complements runtime pinning semantics with API-surface availability checks.

## Risks
- Narrow scope: it validates const usability, not pinning invariants around self-referential types or projection.
- Unsafe-path assertions assume those APIs remain observationally equivalent to the safe ones for plain references.

## Test/build signals
- Strong compile-time signal because the main value is whether these expressions are accepted in const contexts.
- Runtime assertions verify the derived values are identical.
