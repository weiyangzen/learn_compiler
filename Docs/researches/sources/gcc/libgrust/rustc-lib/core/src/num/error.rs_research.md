# Research: sources/gcc/libgrust/rustc-lib/core/src/num/error.rs

## Purpose
`error.rs` defines the core numeric conversion/parsing error types for integers. It centralizes user-facing error text for checked integer conversion failures and string-to-integer parsing failures.

## Important APIs/Data Structures
- `pub struct TryFromIntError(())`
- `TryFromIntError::__description()`
- `impl Display for TryFromIntError`
- `impl From<Infallible> for TryFromIntError`
- `impl From<!> for TryFromIntError`
- `pub struct ParseIntError { kind: IntErrorKind }`
- `pub enum IntErrorKind { Empty, InvalidDigit, PosOverflow, NegOverflow, Zero }`
- `ParseIntError::kind()` and `ParseIntError::__description()`
- `impl Display for ParseIntError`

## Control Flow
- Error values themselves are plain data containers.
- `__description()` methods map enum/internal state to stable human-readable messages.
- Conversions from `Infallible` and `!` use exhaustive `match` to express unreachable code paths without constructing values.
- `ParseIntError::kind()` exposes the specific failure reason behind parsing, behind an unstable feature gate.

## Dependencies
- `crate::convert::Infallible`
- `crate::fmt`

## Integration Points
- Primitive integer `TryFrom` implementations use `TryFromIntError`.
- Primitive integer parsing paths (`from_str_radix`, non-zero integer parsing, etc.) use `ParseIntError` and `IntErrorKind`.
- The displayed strings here become user-visible messages for integer conversion failures.

## Risks
- `IntErrorKind` is `#[non_exhaustive]`, so downstream exhaustive matching must account for future variants.
- The `kind()` and `__description()` access patterns are partly unstable/internal; callers depending on them need feature-gated code.
- This file does not perform parsing itself, so parser implementations elsewhere must map failures to the correct variants consistently.

## Test/Build Signals
- Stable `Display` impls indicate these messages are part of long-lived API behavior.
- Unstable gates include `int_error_matching`, `int_error_internals`, and `never_type`.
- The file includes documentation examples but no local tests.
