# Research: sources/llvm-project/libcxx/test/std/re/re.alg/re.alg.match/extended.pass.cpp

## Purpose
This test validates full-string `std::regex_match` behavior under POSIX extended grammar. It parallels the basic and ECMAScript suites while using extended syntax for grouping, alternation, repetition, backreferences, and bracket expressions.

## Important APIs/Data Structures
The file uses `std::regex_match`, `std::regex`, `std::wregex`, `std::cmatch`, `std::wcmatch`, iterator `std::match_results`, and `std::regex_constants::extended`. It also uses `nosubs`, `match_continuous`, and a `bidirectional_iterator` wrapper.

## Control Flow
`main` contains independent assertion blocks. It checks literals, failures due to full-match semantics, anchors, wildcards, captures, counted repeats like `{3,5}`, alternation length choice, escaped versus real backreferences, bracket classes, collating/equivalence elements, wchar mirrors, and iterator-range matching.

## Dependencies
The test includes `<regex>`, `<cassert>`, `test_macros.h`, and `test_iterators.h`. It relies only on inline string literals and standard-library regex types.

## Integration Points
It is an integration point for the POSIX extended parser and the common regex matching engine. It also verifies that `match_results` state is consistent for char, wchar, and wrapped bidirectional iterators.

## Risks
Extended grammar differs from basic grammar mainly in escaping rules, so parser regressions often appear as accepting the wrong form of group or backreference. Locale-sensitive bracket expressions can also vary if traits behavior changes.

## Test/Build Signals
This runtime `.pass.cpp` test passes when extended regex full-match semantics, capture metadata, failed-match clearing, and wchar/iterator overloads all match the expected assertions.
