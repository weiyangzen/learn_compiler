# Research: sources/llvm-project/libcxx/test/std/re/re.alg/re.alg.search/ecma.pass.cpp

## Purpose
Tests `std::regex_search` conformance for the ECMAScript regular-expression grammar. The file is a broad corpus of positive and negative matches that confirms the selected syntax flag maps pattern syntax to the expected match, prefix, suffix, capture, position, and length results.

## Important APIs/Data Structures
Important APIs are `std::regex_search`, `std::basic_regex`, `std::regex`, `std::wregex`, `std::cmatch`, `std::wcmatch`, `std::match_results`, `sub_match`, `regex_traits::length`, and libc++ `test_iterators` wrappers. The important data is a sequence of literal pattern/input pairs covering unescaped grouping and intervals, ECMAScript assertions, alternatives, lazy/greedy quantifiers, captures, backreferences, character classes, and wide-character variants.

## Control Flow
`main` executes independent assertion blocks. Each block constructs a regex with `std::regex_constants::ECMAScript`, searches a literal character sequence, and checks whether the result exists; successful cases then validate `m.size()`, `m.empty()`, `prefix()`, `suffix()`, `length(n)`, `position(n)`, and `str(n)`. The later blocks repeat the same shape for wide-character inputs when wide characters are available, and selected cases build regexes from custom forward/bidirectional iterators.

## Dependencies
Includes <regex>, <cassert>, "test_macros.h", "test_iterators.h". The test depends on the standard `<regex>` implementation plus libc++ test support for feature macros and iterator adapters.

## Integration Points
`regex_search` sits on top of `basic_regex` parsing and the internal matcher; this file connects grammar parsing, search restart behavior, submatch bookkeeping, iterator-category support, and `match_results` observer semantics. It is a regression net for changes in regex parser nodes, executor backtracking, and capture propagation.

## Risks
The main risks are off-by-one positions, stale prefix/suffix iterators after a failed or zero-length match, capture groups retaining the wrong repetition, grammar-specific escaping being parsed with another grammar's rules, and divergence between `char` and `wchar_t` execution. Because the corpus is large, a localized regex engine change can break apparently unrelated assertions.

## Test/Build Signals
runtime libc++ `.pass.cpp` test using `assert` checks; wide-character coverage is conditionally skipped with `TEST_HAS_NO_WIDE_CHARACTERS`.
