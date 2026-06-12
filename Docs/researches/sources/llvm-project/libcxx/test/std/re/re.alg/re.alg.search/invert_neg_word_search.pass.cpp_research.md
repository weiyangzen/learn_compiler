# Research: sources/llvm-project/libcxx/test/std/re/re.alg/re.alg.search/invert_neg_word_search.pass.cpp

## Purpose
Regression test for PR34310, verifying that inverted negated word classes behave as word-character matches in `regex_search`.

## Important APIs/Data Structures
Uses the overload `std::regex_search(const char*, const std::regex&)` with `std::regex("[^\\W]")`. The important data cases are `HelloWorld` and `_`, both of which should contain word characters.

## Control Flow
`main` runs two direct `assert(std::regex_search(...))` checks. There is no match-results object because the test only cares that the engine reports a match.

## Dependencies
Includes <regex>, <cassert>, "test_macros.h". No external libc++ helper is used beyond `test_macros.h`.

## Integration Points
The test reaches character-class compilation, negated class inversion, and default ECMAScript search dispatch. It catches regressions in the code path that simplifies `[^\W]`.

## Risks
Class negation can be normalized incorrectly, especially when word/non-word classes are represented as bitsets or predicates. A failure would affect common identifier and token regexes.

## Test/Build Signals
runtime libc++ `.pass.cpp` test using `assert` checks.
