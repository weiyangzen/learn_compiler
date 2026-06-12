# Research: sources/gcc/libgrust/rustc-lib/core/src/primitive.rs

## Purpose
`primitive.rs` re-exports Rust primitive types under `core::primitive::*` so macro-generated or otherwise shadow-prone code can refer to the language primitives unambiguously even when local items have the same names.

## Important APIs/data structures
- The file re-exports:
  - scalar primitives: `bool`, `char`, `f32`, `f64`, `i8`, `i16`, `i32`, `i64`, `i128`, `isize`, `u8`, `u16`, `u32`, `u64`, `u128`, `usize`
  - `str`
- There are no custom data structures or functions; this is an API namespace file.

## Control flow
- No runtime control flow exists. The module is a flat sequence of `pub use` statements.
- The surrounding docs explain the main intended flow: macro or generated code should qualify primitive names through `core::primitive::...` to avoid shadowing.

## Dependencies
- Depends on the language primitive namespace itself; there are no crate-internal helper dependencies.
- All exports are marked stable under `feature = "core_primitive"`.

## Integration points
- Used primarily by macros or generated impls that must refer to the builtin primitive types even if local declarations shadow names like `bool`.
- Complements the prelude by providing an explicit escape hatch rather than an implicit import.

## Risks
- Runtime risk is effectively zero.
- The main API risk is omission: if a primitive is missing, generated code can accidentally bind to a user-defined item and compile incorrectly or fail unexpectedly.
- Consumers may incorrectly assume this module is for ordinary programming rather than hygiene-safe qualification in generated code.

## Test/build signals
- The top-level docs include a `compile_fail` example and corrected example, which are the main verification signals here.
- Stability annotations on each re-export confirm this is a supported namespace contract.
