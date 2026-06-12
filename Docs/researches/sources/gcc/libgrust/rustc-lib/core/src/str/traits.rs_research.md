# Research: sources/gcc/libgrust/rustc-lib/core/src/str/traits.rs

## Purpose
This file provides trait implementations related to `str`, with two main responsibilities: implementing comparison and indexing behavior for string slices, and defining the `FromStr` parsing trait plus the built-in `bool` parser. It is the layer that turns `str` into an indexable primitive with UTF-8-aware range semantics and plugs string parsing into the wider trait system.

## Important APIs and data structures
- Comparison trait impls:
  - `Ord`, `PartialOrd`, `PartialEq`, and `Eq` for `str`, all defined in terms of underlying byte slices.
- Indexing trait impls:
  - `ops::Index<I>` and `ops::IndexMut<I>` for any `I: SliceIndex<str>`.
  - Unsafe `SliceIndex<str>` impls for `RangeFull`, `Range<usize>`, `RangeTo<usize>`, `RangeFrom<usize>`, `RangeInclusive<usize>`, and `RangeToInclusive<usize>`.
- Failure helper:
  - `str_index_overflow_fail()` panics when inclusive ranges attempt to extend to `usize::MAX` and would overflow when converted to exclusive end indices.
- Parsing abstraction:
  - `pub trait FromStr { type Err; fn from_str(&str) -> Result<Self, Self::Err>; }`
  - `impl FromStr for bool`, which accepts only `"true"` and `"false"` and otherwise returns `ParseBoolError`.

## Control flow
- String comparison is deliberately simple: all comparison impls delegate to `self.as_bytes()` and then use slice comparison semantics. That means ordering is lexicographic by UTF-8 byte sequence, not locale-aware text collation.
- Generic indexing calls `index.index(self)` or `index.index_mut(self)`, pushing the real boundary logic into the `SliceIndex<str>` implementations below.
- Each `SliceIndex<str>` impl follows the same structure:
  - safe `get`/`get_mut` validate range shape and UTF-8 boundaries with `slice.is_char_boundary(...)`;
  - unchecked variants compute raw pointers by reinterpreting the `str` as `[u8]` and constructing a subslice pointer with `ptr::slice_from_raw_parts` or `_mut`;
  - panicking `index`/`index_mut` either return the validated slice or forward to `super::slice_error_fail`, except inclusive forms which first guard against `usize::MAX` overflow via `str_index_overflow_fail`.
- Range adapters differ only in how they normalize indices:
  - `RangeFull` always succeeds;
  - `Range` checks both `start <= end` and both endpoints as boundaries;
  - `RangeTo` and `RangeFrom` validate just one endpoint;
  - inclusive forms convert to exclusive ranges by adding 1 to the end bound after ensuring it is not `usize::MAX`.
- `FromStr` itself is only a trait declaration here. The concrete `bool` parser is a small exact-match branch over `"true"` and `"false"`, with all other spellings rejected.

## Dependencies
- `crate::cmp::Ordering` underlies comparison trait outputs.
- `crate::ops` provides the range and indexing traits/types used in the impls.
- `crate::ptr` is used to build unsized raw `str` subslice pointers from byte pointers.
- `crate::slice::SliceIndex` is the key abstraction this file specializes for string slices.
- `super::ParseBoolError` and `super::slice_error_fail` connect this file back to sibling definitions in the parent `str` module.

## Integration points
- All indexing syntax on string slices, such as `&s[a..b]`, `&s[..b]`, and mutable variants, ultimately resolves through the `SliceIndex<str>` implementations defined here.
- Safe helper methods in `mod.rs` like `get`, `get_mut`, `get_unchecked`, and the deprecated `slice_unchecked` wrappers delegate directly into these trait impls.
- Panic behavior for invalid slice access is intentionally centralized with `mod.rs` through `slice_error_fail`, so user-facing diagnostics stay consistent across indexing APIs.
- `str::parse()` in `mod.rs` is just a front-end to the `FromStr` trait defined here, making this file the trait-level bridge from strings to typed parsing.

## Risks
- The `SliceIndex<str>` impls are `unsafe` because they manufacture raw subslice pointers. They rely on the preceding character-boundary checks being exactly right.
- All range logic is byte-index-based. Callers who think in characters rather than bytes will hit panics or `None`, and any future changes must preserve that distinction precisely.
- Inclusive ranges are subtle because of `end + 1` normalization. The explicit `usize::MAX` guard prevents wraparound; removing or weakening it would introduce unsound pointer math.
- Comparison semantics are intentionally bytewise, which is correct for Rust `str` but easy to misinterpret as human-language ordering.
- `FromStr for bool` is strict and case-sensitive. Upstream code expecting looser parsing must not treat this as a forgiving parser.

## Test/build signals
- The file is heavily marked with stability attributes on both trait impls and the `FromStr` surface, showing it is part of long-lived standard-library contract area.
- Documentation examples on range slicing and `FromStr` provide embedded semantic checks for panics, safe slicing, and parser usage.
- There are no local `#[test]` items. Validation signal comes from doc examples, the shared slicing panic helper, and the fact that essentially every user-facing `str` slicing API depends on these implementations.
