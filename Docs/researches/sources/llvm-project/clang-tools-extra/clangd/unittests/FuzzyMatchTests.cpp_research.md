# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/FuzzyMatchTests.cpp

## Purpose

This file tests clangd's fuzzy string matching and ranking logic. It verifies whether patterns match candidate identifiers, which character spans are selected, how candidates are ranked, selected exact score boundaries, and how identifier text is segmented into character roles.

## Important APIs/data structures

- `ExpectedMatch` stores the candidate word and optional bracket annotation describing the expected matched characters. If brackets do not change the text, annotation checking is disabled.
- `MatchesMatcher` is a custom gmock matcher that constructs `FuzzyMatcher`, calls `match()`, and compares both existence/score and `dumpLast()` annotation output.
- `matches()` is the concise assertion helper for match/no-match and optional exact score checks.
- `RankMatcher` checks that one pattern matches every listed candidate and that scores are monotonically non-increasing in the given order.
- `ranks()` wraps `RankMatcher` for readable ranking tests.
- `segment()` calls `calculateRoles()` over a byte string and prints `CharRole` values as compact symbols.

## Control flow

The `Matches` test enumerates many pattern/candidate pairs and asserts acceptance or rejection. It covers empty patterns, underscores, camel case, punctuation separators, case sensitivity, long strings, whitespace, repeated characters, and intentionally unsupported segmentations such as matching `printf` inside `sprintf`.

`Ranking` feeds ordered candidate lists to one pattern and fails if a later candidate receives a higher score than an earlier one. `Scoring` pins a few exact score values to guard score ranges, while `InitialismAndPrefix` compares initialism and prefix scores. `Segmentation` separately validates role calculation for names like `std::basic_string`, `XMLHttpRequest`, mixed-case/digit text, and a UTF-8 byte sequence.

## Dependencies

The file includes `FuzzyMatch.h`, gtest/gmock, and `<optional>`. It uses LLVM string and stream types indirectly through the matcher APIs and `FuzzyMatcher::dumpLast()`.

## Integration points

Fuzzy matching feeds clangd features that rank completion items, symbols, commands, and similar user-facing filtered lists. The annotation output from `dumpLast()` is used here as a debug and oracle channel, so matching quality is tested in terms of both binary acceptance and highlighted subsequences.

## Risks

Exact score assertions are intentionally sparse because score formulas are fragile. Ranking expectations are more robust but still encode product decisions about case, prefix, separator, and initialism preference. The segmentation test treats non-ASCII as bytes, demonstrated by `naive` with a two-byte accented character, so Unicode-aware matching changes would affect expectations. Long negative cases guard against over-permissive subsequence matching and performance-sensitive pathological inputs.

## Test/build signals

The file is a self-contained gtest suite for `FuzzyMatch`. Passing signals are successful custom gmock matcher checks, stable debug annotation output, monotonic ranking order, selected exact float scores via `FloatEq`, and expected character-role segmentation strings.
