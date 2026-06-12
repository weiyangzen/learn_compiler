# Research: sources/gcc/libgrust/rustc-lib/core/src/str/pattern.rs

## Purpose
This file defines the unstable string Pattern API that powers the stable pattern-accepting methods on `str`. It provides the generic abstraction for matching different pattern kinds against a haystack string, including single characters, character sets, predicates, and substring needles. It also contains the concrete searcher implementations, including the optimized two-way substring search algorithm used for `&str` needles.

## Important APIs and data structures
- Core traits:
  - `Pattern<'a>` builds a searcher for a given haystack and provides convenience methods like `is_contained_in`, `is_prefix_of`, `is_suffix_of`, `strip_prefix_of`, and `strip_suffix_of`.
  - `unsafe trait Searcher<'a>` defines forward search via `next`, plus default helpers `next_match` and `next_reject`.
  - `unsafe trait ReverseSearcher<'a>` defines reverse search via `next_back`, plus `next_match_back` and `next_reject_back`.
  - `DoubleEndedSearcher<'a>` is a marker trait for searchers whose forward and reverse traversals are fully symmetric enough to back a `DoubleEndedIterator`.
- Step representation:
  - `SearchStep::{Match, Reject, Done}` is the fundamental control token emitted by searchers.
- Character-oriented searchers:
  - `CharSearcher<'a>` stores haystack, forward/back cursors, the target `char`, and its UTF-8 encoding.
  - `MultiCharEq`, `MultiCharEqPattern`, and `MultiCharEqSearcher<'a, C>` generalize char matching to `&[char]` and predicate closures.
  - Public wrappers `CharSliceSearcher` and `CharPredicateSearcher` adapt these generic searchers to concrete `Pattern` impls.
- Substring-oriented searchers:
  - `StrSearcher<'a, 'b>` stores the haystack, needle, and an internal `StrSearcherImpl`.
  - `StrSearcherImpl` switches between `Empty(EmptyNeedle)` and `TwoWay(TwoWaySearcher)`.
  - `TwoWaySearcher` carries critical factorization state, byte fingerprint acceleration (`byteset`), position/end cursors, and memorization fields for short-period needles.
- Strategy abstraction:
  - `TwoWayStrategy`, plus `MatchOnly` and `RejectAndMatch`, lets the two-way engine either skip directly to matches or emit intermediate reject segments.

## Control flow
- The high-level flow is trait-driven:
  - `str` methods call `Pattern::into_searcher`;
  - consumers then loop over `Searcher::next`/`ReverseSearcher::next_back` or use the default match helpers.
- `Pattern` default methods are mostly adapters around the searcher stream. Prefix and suffix checks inspect the first search step from the front or back and then use unchecked slicing only after boundary-safe indices are guaranteed by the trait contract.
- `CharSearcher` has two execution modes:
  - `next` and `next_back` iterate by decoded `char`, advancing `finger` or `finger_back` on UTF-8 boundaries and emitting either `Match` or `Reject`;
  - `next_match` and `next_match_back` optimize by scanning bytes with `memchr`/`memrchr` for the last UTF-8 byte of the target character, then verifying the full encoded sequence before returning a match.
- Multi-character and predicate patterns are simpler: `MultiCharEqSearcher` iterates via `char_indices`, computes each character's byte width from iterator length deltas, and tests the current character through a `MultiCharEq::matches` callback.
- `&str` patterns use `StrSearcher::new`:
  - empty needles use `EmptyNeedle`, which alternates zero-length matches with rejected character spans;
  - non-empty needles use `TwoWaySearcher::new`, which computes critical factorizations and chooses short-period vs. long-period handling.
- The two-way algorithm flow:
  - precompute critical positions, period, and a 64-bit byte fingerprint;
  - in `next`, use the tail byte to cheaply reject impossible alignments, then compare the right half of the needle, then the left half, and jump by factorization-informed offsets on mismatch;
  - in `next_back`, mirror the logic from the end cursor using the reverse critical factorization;
  - for `RejectAndMatch`, emit reject intervals early; for `MatchOnly`, suppress rejects and keep searching until a match or exhaustion.
- `StrSearcher` repairs reject intervals from the two-way engine to UTF-8 boundaries before exposing them through `SearchStep`, because the byte-oriented algorithm itself only guarantees exact match boundaries.

## Dependencies
- `crate::slice::memchr` provides `memchr` and `memrchr`, which are the fast path for single-character search.
- `crate::cmp` is used throughout the substring search implementation for cursor correction and factorization selection.
- `crate::fmt` supports debugging derives and formatting integration for the searcher structs.
- The file depends on `super::CharIndices` from `str::iter` for multi-character and predicate searchers.
- All implementations assume the haystack and any `&str` needle are valid UTF-8 and that `Searcher` contracts are strong enough to justify unchecked slicing by callers elsewhere in `core::str`.

## Integration points
- This file is the behavioral backend for `str` methods in `mod.rs` such as `contains`, `find`, `split`, `matches`, `trim_matches`, and all reverse-search variants.
- Iterator types in `iter.rs` consume `Searcher` and `ReverseSearcher` implementations from here to expose public iteration APIs.
- `CharSearcher`, `StrSearcher`, and the wrapper searchers form the concrete associated types behind stable pattern use on `char`, `&str`, `&[char]`, closures, and references like `&&str` or `&String`.
- The unsafe boundary contract here is foundational for `traits.rs` and `mod.rs` methods that slice strings using indices returned by searchers without rechecking.

## Risks
- `Searcher` and `ReverseSearcher` are unsafe traits. Any implementation that yields indices not aligned to UTF-8 character boundaries can cause unsound unchecked slicing in downstream callers.
- The optimized `CharSearcher` match-only paths temporarily allow internal cursors to sit off UTF-8 boundaries while scanning bytewise. That is intentional, but the method must always restore a valid boundary before returning.
- `StrSearcher` is split between Unicode-safe public semantics and byte-oriented internal matching. The boundary-repair logic around `Reject` steps is critical; mistakes there could break `trim_matches` and iterator consumers that expect valid segmentation.
- Empty-needle behavior is nontrivial and intentionally alternates zero-length matches and rejected characters. Regressions here can easily produce infinite loops or duplicate empty splits.
- The two-way algorithm is correctness-sensitive and heavily optimized. The short-period memorization fields (`memory`, `memory_back`) and reverse critical factorization path are especially error-prone because overlapping matches and reverse traversal must stay consistent with trait guarantees.

## Test/build signals
- The whole file is behind `#![unstable(feature = "pattern", issue = "27721")]`, signaling an internal-but-important contract that still backs stable `str` methods.
- Rich inline documentation and examples cover pattern kinds and expected behavior, functioning as doctest-level behavioral specification.
- Extensive `#[inline]` usage and specialized paths (`MatchOnly` vs. `RejectAndMatch`, `memchr` fast paths) signal that performance is a major design constraint, not just correctness.
- There are no local unit tests in this file. Confidence comes from trait invariants, documentation examples, and integration behavior exercised through the public `str` APIs that depend on these searchers.
