# Research: sources/gcc/libgrust/rustc-lib/core/src/macros/mod.rs

## Purpose

This file defines the core exported macros and the declarations for compiler-built-in macros. It is the user-facing macro layer for panic/assertion behavior, formatting, placeholder macros, and compile-time diagnostics in `core`.

## Important APIs/Data Structures

- User-facing `macro_rules!` macros in the visible portion of the file:
  - `panic!`
  - `assert_eq!`
  - `assert_ne!`
  - `debug_assert!`
  - `debug_assert_eq!`
  - `debug_assert_ne!`
  - `matches!`
  - deprecated `r#try!`
  - `write!`
  - `writeln!`
  - `unreachable!`
  - `unimplemented!`
  - `todo!`
- `pub(crate) mod builtin`
  - Declares compiler-built-in macros such as `compile_error!` and `format_args!`
  - Uses `#[rustc_builtin_macro]` rather than implementing expansion in Rust source

## Control Flow

Most macros are thin routing layers:

- `panic!` dispatches by argument shape to `panicking::panic`, `panic_str`, or `panic_fmt`.
- `assert_eq!` and `assert_ne!` evaluate both operands once via pattern matching on references, compare them, and call `panic!` with formatted diagnostics on failure.
- `debug_assert*` macros guard the corresponding assertion macro behind `cfg!(debug_assertions)`.
- `matches!` expands to a `match` expression returning `true` or `false`.
- `r#try!` pattern-matches `Result`, returning early on `Err` after `From::from` conversion.
- `write!` and `writeln!` lower to `write_fmt` using `format_args!` or `format_args_nl!`.
- `unreachable!`, `unimplemented!`, and `todo!` are specialized panic shorthands with fixed message prefixes.

The `builtin` submodule does not contain runtime logic; it is a declaration surface telling the compiler which macro names exist and what stability metadata they carry.

## Dependencies

- `$crate::panicking`, `$crate::format_args!`, `$crate::format_args_nl!`
- `$crate::cfg!`, `$crate::assert!`, `$crate::convert::From`, `$crate::result::Result`
- Formatting traits and `write_fmt` callers in `fmt`/`io` ecosystems
- Compiler support for `#[rustc_builtin_macro]`

## Integration Points

- Core assertion and panic behavior across the crate graph expands through these macros.
- `write!`/`writeln!` connect the macro layer to formatting infrastructure.
- Deprecated `r#try!` documents older error-propagation behavior while steering callers to `?`.
- The builtin declarations are a direct integration point with compiler macro expansion rather than ordinary library code.

## Risks

- Macro changes here affect source compatibility and diagnostics for a large portion of Rust code.
- Assertion macros are careful to avoid double evaluation and unnecessary stack-slot initialization; altering those patterns can cause subtle performance regressions.
- `panic!` routing must remain aligned with panic runtime entry points declared elsewhere in `core`.
- The builtin submodule is compiler-coupled; source signatures and stability metadata must match compiler expectations exactly.

## Test/Build Signals

- The file contains extensive examples for common macros, indicating significant doc-test and documentation value.
- Stability, deprecation, and internal-unstable attributes are pervasive, showing this is a high-compatibility, compiler-integrated surface.
- `#[macro_export]` and `#[rustc_builtin_macro]` are direct signals that this file shapes both user syntax and compiler expansion behavior.
