# Research: sources/gcc/libgrust/rustc-lib/core/src/str/mod.rs

## Purpose
This file is the top-level `core::str` module for libgrust's imported Rust core library surface. It wires together submodules such as `converts`, `error`, `iter`, `traits`, `validations`, and `pattern`, re-exports the stable and unstable public APIs they provide, and defines the inherent `impl str` methods that form the bulk of the primitive string-slice interface. The module is responsible for exposing byte-level access, UTF-8 boundary checks, slicing, searching, splitting, trimming, ASCII transforms, escaping, parsing, and iterator construction.

## Important APIs and data structures
- `impl str` is the central surface. Key low-level methods are `len`, `is_empty`, `is_char_boundary`, `as_bytes`, `as_bytes_mut`, `as_ptr`, `as_mut_ptr`, `get`, `get_mut`, `get_unchecked`, `get_unchecked_mut`, `split_at`, and `split_at_mut`.
- Pattern-driven query methods delegate into `pattern::Pattern`: `contains`, `starts_with`, `ends_with`, `find`, `rfind`, `strip_prefix`, `strip_suffix`, `trim_*_matches`, `split*`, `rsplit*`, `matches`, `rmatches`, `match_indices`, and `rmatch_indices`.
- Iterator constructors wrap `iter` module types: `Chars`, `CharIndices`, `Bytes`, `Lines`, `SplitWhitespace`, `SplitAsciiWhitespace`, `EncodeUtf16`, `Split`, `RSplit`, `SplitTerminator`, `SplitN`, `Matches`, `MatchIndices`, and related reverse variants.
- Internal helpers include `slice_error_fail`, which centralizes panic formatting for invalid string slicing, and the imported `truncate_to_char_boundary`, which prevents diagnostic rendering from cutting through UTF-8 code points.
- Trait impls at the end connect `str` to broader core traits: `AsRef<[u8]>`, `Default for &str`, and `Default for &mut str`.

## Control flow
- Module initialization is mostly declarative: declare submodules, import searcher traits, re-export selected items, then enter the primitive `impl str`.
- Most inherent methods are thin wrappers:
  - raw/checked slicing methods dispatch into `SliceIndex<str>` implementations from `traits.rs`;
  - search and prefix/suffix methods delegate to `Pattern::into_searcher` and then consume `Searcher` or `ReverseSearcher` steps;
  - split and match iterators allocate small iterator-state wrappers such as `SplitInternal`, `SplitNInternal`, `MatchesInternal`, and `MatchIndicesInternal`;
  - whitespace and ASCII helpers usually compose other `str` methods or `[u8]` helpers rather than owning complex logic locally.
- Error flow for slicing is centralized. Indexing failures call `slice_error_fail`, which first truncates the rendered string to a char boundary, then distinguishes three cases: out-of-bounds, `begin > end`, and non-character-boundary slicing.
- Methods that promise UTF-8-safe substrings usually validate boundaries first, then use `unsafe` slicing internally once preconditions are established. This pattern appears in `split_at`, `split_at_mut`, `trim_*_matches`, and single-use prefix/suffix stripping.
- Trimming control flow is pattern-based rather than whitespace-specialized: `trim` calls `trim_matches`, `trim_start` calls `trim_start_matches`, and `trim_end` calls `trim_end_matches`, with whitespace closures providing the actual predicate.

## Dependencies
- Internal module dependencies:
  - `pattern` for `Pattern`, `Searcher`, `ReverseSearcher`, and `DoubleEndedSearcher`;
  - `iter` for all public iterator types and internal iterator-state structs;
  - `traits` for `FromStr`;
  - `validations` for `next_code_point` re-export and `truncate_to_char_boundary`;
  - `converts` for UTF-8 checked/unchecked conversions;
  - `error` for `ParseBoolError` and `Utf8Error`.
- Core crate dependencies:
  - `crate::mem` for layout-preserving transmute in `as_bytes`;
  - `crate::slice` and `crate::slice::SliceIndex` for range-based slicing and raw mutable slice reconstruction;
  - `crate::char` for escaping and character iteration support.
- The file assumes neighboring modules uphold invariants, especially that `Searcher` outputs valid UTF-8 boundaries and that `from_utf8_unchecked_mut` is only used with valid byte sequences.

## Integration points
- This module is the integration hub for the string subsystem. External users call `str` inherent methods here, but much of the actual work lands in:
  - `pattern.rs` for generic matching/search;
  - `iter.rs` for iterator behavior and state machines;
  - `traits.rs` for range indexing semantics;
  - `validations.rs` and `converts.rs` for UTF-8 correctness.
- The unstable re-export `next_code_point` and `lossy` module expose internals for other core/std components that need UTF-8-aware decoding or lossy formatting.
- `parse` bridges the primitive string API to the generic `FromStr` ecosystem, making `str` the entry point for parsing primitive and user-defined types.
- ASCII mutation methods integrate with mutable byte-slice helpers, relying on `str` and `[u8]` having compatible layouts while preserving UTF-8 validity by only changing ASCII bytes.

## Risks
- The file contains many `unsafe` operations whose soundness depends on UTF-8 boundary checks done just before use. Any regression in `SliceIndex<str>`, searcher boundary guarantees, or raw byte mutation rules could violate `str` invariants.
- `slice_error_fail` walks backward to locate the enclosing code point for diagnostics. If boundary helpers changed incorrectly, panic reporting itself could misbehave.
- Several APIs are intentionally asymmetric:
  - `split` can be double-ended only for some patterns;
  - `match_indices` and `rmatch_indices` choose first vs. last non-overlapping matches differently for overlapping needles;
  - deprecated names like `trim_left` and `trim_right` remain as compatibility shims.
- `as_bytes_mut`, `as_mut_ptr`, and unchecked slice methods expose mutation and raw-pointer escape hatches. Misuse by callers can create invalid UTF-8 and immediate undefined behavior once the `str` is observed again.
- Large portions of behavior are delegated. Bugs may present as if they are in `mod.rs` even when the root cause is in `iter.rs`, `pattern.rs`, or `traits.rs`.

## Test/build signals
- The file is heavily annotated with `#[stable]`, `#[unstable]`, `#[rustc_const_stable]`, and deprecation metadata, indicating it is part of a compiler-imported standard library surface with compatibility obligations.
- Extensive doc examples across nearly every method act as embedded doctest signals for expected semantics, especially around UTF-8 boundaries, splitting behavior, trimming, and ASCII-only transforms.
- `#[cfg(not(test))]` on the primitive `impl str` indicates the test configuration uses alternate handling for the lang item implementation.
- There are no local `#[test]` functions in this file; validation signal is primarily through documentation examples, trait contracts, and integration with the rest of `core::str`.
