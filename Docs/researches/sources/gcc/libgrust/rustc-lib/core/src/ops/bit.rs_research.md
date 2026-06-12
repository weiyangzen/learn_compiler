# Research: sources/gcc/libgrust/rustc-lib/core/src/ops/bit.rs

## Purpose
This file defines the overloadable bitwise and shift operator traits plus built-in impls for primitive boolean and integer types. It is the trait layer behind `!`, `&`, `|`, `^`, `<<`, `>>`, and the corresponding assignment operators.

## Important APIs/data structures
- Traits: `Not`, `BitAnd`, `BitOr`, `BitXor`, `Shl`, `Shr`.
- Assignment traits: `BitAndAssign`, `BitOrAssign`, `BitXorAssign`, `ShlAssign`, `ShrAssign`.
- Associated `Output` types on non-assignment traits.
- Macro families:
  - `not_impl!`, `bitand_impl!`, `bitor_impl!`, `bitxor_impl!`
  - `shl_impl!`, `shl_impl_all!`, `shr_impl!`, `shr_impl_all!`
  - matching assignment impl generators
- Lang items such as `#[lang = "bitand"]`, `#[lang = "shl"]`, and `#[lang = "not"]`.

## Control flow
- Traits are declared first with docs and diagnostics, then macro instantiations emit primitive impls.
- Bitwise primitive impls are direct delegates to the corresponding built-in operators.
- Shift traits are generated across many combinations of LHS integer types and RHS integer widths, reflecting that Rust allows several RHS integral types for shifts.
- Assignment impls mutate through native compound operators, preserving compiler-defined shift and bitwise behavior.

## Dependencies
- Rust compiler lang-item wiring and on-unimplemented diagnostics.
- Helper macros for forwarding reference-based operator impls.
- Primitive operator semantics implemented by the compiler/backend.

## Integration points
- Re-exported by `ops/mod.rs` and used by `Wrapping<T>` to implement modular shift and bitwise behavior.
- Provides the trait contracts that user-defined flag types, bitsets, and numeric wrappers implement to overload bitwise syntax.
- Shift traits interact with integer methods like `wrapping_shl` indirectly through wrapper types, but the built-in primitive impls here stay minimal.

## Risks
- Shift impl matrices are macro-generated and easy to regress if a type combination is accidentally dropped.
- Because `&&` and `||` are not overloadable, users often conflate bitwise and logical operators; diagnostics in this file help but cannot fully prevent misuse.
- Lang-item or signature drift would break compiler desugaring and generic operator code.

## Test/build signals
- The file includes many examples for primitive and custom-type bitwise overloading.
- No inline unit tests are present; correctness is exercised indirectly by the compiler, standard library, and any crate using bitwise operators.
- Stability annotations show a mature API, with assignment traits stabilized later than the base operators.
