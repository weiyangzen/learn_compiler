# Research: sources/gcc/libgrust/rustc-lib/core/tests/nonzero.rs

## Purpose
This file validates the `NonZero*` integer wrappers across construction, option niche optimization, matching, parsing, conversion, bitwise operations, const usability, and pattern matching against constants that contain private nonzero fields.

## Important APIs and Data Structures
It exercises `NonZeroU32`, `NonZeroI32`, `NonZeroU8`, and `NonZeroI8`, using `new`, `new_unchecked`, `get`, `TryFrom`, `FromStr`, and bitwise `BitOr` / `BitOrAssign`. The nested `atom` module defines a private-field `Atom` containing a `NonZeroU32`, and the `atom!` macro exposes a constant-pattern test case.

## Control Flow
Early tests check unsafe construction and the niche layout guarantee that `Option<NonZeroT>` is the same size as `NonZeroT`. The next group validates pattern matching over options, `Rc`, `Arc`, vectors, and strings. `test_match_nonzero_const_pattern` confirms that a constant with a private `NonZero` field can still be used as a match pattern. Later tests cover conversions, parse error kinds, bitwise operations that preserve nonzeroness, and const-context use of `new` and `get`.

## Dependencies
Dependencies include `core::convert::TryFrom`, `core::num::{IntErrorKind, ...}`, `std::mem::size_of`, and standard library container types in the option-matching tests.

## Integration Points
`lib.rs` loads this file as `mod nonzero;`. It is otherwise self-contained.

## Risks
Several checks intentionally rely on representation-level guarantees, especially the niche optimization for `Option<NonZeroT>`. The use of `new_unchecked` is safe in context but would be dangerous if copied carelessly outside tests. Pattern matching with constants also depends on compiler behavior around const evaluation and visibility.

## Test/Build Signals
Signals are all `#[test]` assertions. Build success requires the `int_error_matching` feature gate because the parser tests compare `IntErrorKind` values directly.
