# Research: sources/gcc/libgrust/rustc-lib/core/src/slice/ascii.rs

## Purpose
This file implements ASCII-focused helper methods on `[u8]`, including classification, case-insensitive comparison, and in-place case conversion. It also provides an optimized internal `is_ascii` scan that uses word-sized loads when profitable.

## Important APIs/data structures
- Inherent methods on `[u8]` under `#[lang = "slice_u8"]` and `#[cfg(not(test))]`:
  - `is_ascii()`
  - `eq_ignore_ascii_case(&[u8])`
  - `make_ascii_uppercase()`
  - `make_ascii_lowercase()`
- Internal helpers:
  - `contains_nonascii(v: usize) -> bool`
  - `is_ascii(s: &[u8]) -> bool`
- No custom structs are introduced; the file extends the primitive byte slice type.

## Control flow
- `eq_ignore_ascii_case` first checks length equality, then zips both slices and compares each byte with `u8::eq_ignore_ascii_case`.
- The mutating case-conversion methods iterate byte-by-byte and delegate to per-byte ASCII conversion routines.
- `is_ascii` chooses between two paths:
  - a scalar `iter().all(|b| b.is_ascii())` fallback for short or awkwardly aligned inputs
  - a word-at-a-time scan for larger slices
- The optimized path:
  - computes alignment offset
  - reads a first unaligned `usize`
  - loops over aligned middle words
  - reads a final unaligned trailing word
  - rejects early if any word contains a high bit in any byte

## Dependencies
- Uses `crate::mem` for `size_of::<usize>()` and `align_of::<usize>()`.
- Depends on byte-slice iteration and per-byte ASCII methods defined elsewhere in `core`.

## Integration points
- Extends the standard byte-slice API surface used by `str`, parsers, protocol code, and casing utilities that operate on ASCII-only data.
- The optimization strategy mirrors other low-level byte-processing code in `core`, making it a building block for higher-level ASCII validation without allocation.

## Risks
- The optimized `is_ascii` path uses unsafe unaligned and aligned loads; correctness depends on careful length and alignment checks.
- Architectures where `usize` alignment is unusual are explicitly routed to the scalar fallback, which prevents incorrect assumptions but makes this code sensitive to target-specific behavior.
- These APIs are ASCII-only; callers using them for Unicode semantics would get intentionally incomplete behavior.

## Test/build signals
- Public methods are marked stable since Rust 1.23, indicating long-standing API surface.
- The `#[cfg(not(test))]` inherent impl suggests tests may substitute or expose methods differently elsewhere in the slice test setup.
- No local tests are present in the file; likely validation comes from slice/ASCII test suites and rustdoc examples in surrounding modules.
