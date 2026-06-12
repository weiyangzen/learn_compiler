# Research: sources/gcc/libgrust/rustc-lib/core/tests/pattern.rs

## Purpose
Stress-tests the `std::str::pattern` searcher API, especially single-character searching over ASCII and multibyte UTF-8 text, forward and reverse iteration, match/reject iteration, and convergence of double-ended searchers.

## Important APIs/data structures
- `std::str::pattern::*`, especially `Searcher`, `ReverseSearcher`, `SearchStep`
- `search_asserts!` macro: drives a sequence of searcher method calls and compares them to an expected trace.
- Local `Step` enum with variants `Matches`, `Rejects`, `InRange`, `Done`.
- `STRESS`: multibyte string crafted to share byte patterns across characters.

## Control flow
Each test builds a searcher from a haystack and needle, repeatedly calls methods like `next`, `next_back`, `next_match`, `next_match_back`, `next_reject`, or `next_reject_back`, converts the outputs into local `Step` values, and compares the whole trace against a hand-authored expectation. The progression moves from simple ASCII and multilingual examples to the `STRESS` corpus, then into a regression test for alternating double-ended traversal to ensure front/back search state converges correctly.

## Dependencies
- Depends on the unstable-ish pattern-searcher interfaces exposed through `std::str::pattern`.
- Uses UTF-8 string literals with Latin, Chinese, Thai, Hangul, Yi, and emoji code points.

## Integration points
- Encodes contract expectations for low-level searcher implementations that back higher-level string methods like `find`.
- Specifically guards behavior when optimized implementations temporarily inspect non-boundary bytes during match search.

## Risks
- The file documents and depends on subtle internal invariants around Unicode boundaries and memchr-style optimizations.
- Coverage is intentionally centered on single-character searchers; broader pattern forms such as substring searchers are not exercised here.
- Expected index traces are brittle but necessary for catching regressions in search-state advancement.

## Test/build signals
- Dense table-driven tests with explicit expected traces make regressions easy to localize.
- The `double_ended_regression_test` is a targeted signal for a previously reported bug.
