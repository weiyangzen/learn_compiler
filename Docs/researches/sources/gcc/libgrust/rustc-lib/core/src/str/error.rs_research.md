# Research: sources/gcc/libgrust/rustc-lib/core/src/str/error.rs

## Purpose

This file defines small error types for string-related parsing and decoding, primarily UTF-8 decoding failures and boolean parsing failures.

## Important APIs and Data Structures

- `pub struct Utf8Error`
  - fields:
    - `valid_up_to: usize`
    - `error_len: Option<u8>`
  - methods:
    - `valid_up_to() -> usize`
    - `error_len() -> Option<usize>`
  - trait impl:
    - `fmt::Display`
- `pub struct ParseBoolError`
  - field:
    - `_priv: ()`
  - trait impl:
    - `fmt::Display`
- `Utf8Error` is the key structure because it preserves both the last known-valid byte boundary and whether the failure is incomplete input or a concrete invalid sequence length.

## Control Flow

- This file is mostly declarative:
  - define the error structs
  - expose accessors that translate stored internal fields into public values
  - format user-facing error messages in `Display`
- `Utf8Error::error_len` maps `Option<u8>` to `Option<usize>`, which preserves a compact internal representation while exposing ergonomic public output.
- `Display` for `Utf8Error` branches on `error_len`:
  - `Some(len)` => invalid sequence of `len` bytes at `valid_up_to`
  - `None` => incomplete sequence starting at `valid_up_to`

## Dependencies

- `crate::fmt` for `Display` implementations
- The file is consumed by `str::converts` and other UTF-8 validation/parsing logic elsewhere in the `str` module tree

## Integration Points

- `Utf8Error` is the error type returned by `from_utf8`-style conversion APIs and by other string/byte decoding surfaces.
- The `valid_up_to` and `error_len` accessors are designed for incremental or lossy recovery logic; the file’s own docs show rebuilding a lossy decoder by:
  - taking the valid prefix
  - inserting `U+FFFD`
  - skipping the invalid sequence when its length is known
- `ParseBoolError` integrates with `bool` parsing via `FromStr`, giving the `str` module a simple parse-failure type for the literal `true` / `false` contract.

## Risks

- `Utf8Error` does not carry the offending bytes, only the boundary and optional invalid-length metadata. Consumers that need the exact invalid sequence must reconstruct it from the original input.
- `error_len == None` is semantically important: it means incomplete trailing data, not “unknown random error”. Code that conflates `None` with ordinary invalidity can break streaming decoders.
- `ParseBoolError` intentionally hides internal state with `_priv`; external construction or extension is not part of the API.

## Test/Build Signals

- The file includes a substantial doc example showing how `Utf8Error` supports manual lossy decoding without allocation. That example acts as a behavioral contract for downstream recovery code.
- Both types derive standard comparison/debug traits, which simplifies unit testing and stable equality assertions.
- `Utf8Error` method stability history shows incremental API growth:
  - base type stable since 1.0
  - `valid_up_to` stable since 1.5
  - `error_len` stable since 1.20
  This signals that downstream code should expect these accessors to be the intended public inspection path.
