# Research: sources/llvm-project/libcxx/test/std/re/re.alg/re.alg.match/inverted_character_classes.pass.cpp

## Purpose
This test checks that ECMAScript inverted character classes and shorthand classes match and reject the correct characters, including cases from PR40904.

## Important APIs/Data Structures
The file uses `std::regex_match` and `std::regex` with default ECMAScript syntax. Assertions exercise bracket expressions containing literals, negation, `\\s`, `\\S`, `\\w`, `\\W`, `\\d`, and `\\D`.

## Control Flow
`main` is a direct sequence of assertions. It first compares positive and negative literal classes for `"X"`, then combines shorthand classes with `^`, checks word and non-word behavior for `"X"` and `"_"`, verifies digit/non-digit PR40904 cases, and closes with whole-string matches using alternation and `[\\s\\S]+`.

## Dependencies
The file includes `<cassert>`, `<regex>`, and `test_macros.h`. It is marked `UNSUPPORTED: c++03`, matching the test-suite constraints for this case.

## Integration Points
The integration point is the character-class compiler inside the ECMAScript regex parser. It validates how class negation combines with class atoms that already represent sets or complements.

## Risks
The highest risk is double-negation mishandling when a shorthand class is placed inside an inverted bracket expression. Another risk is treating `_` incorrectly in `\\w`/`\\W`.

## Test/Build Signals
This runtime `.pass.cpp` test passes if all class membership assertions hold and no unexpected `std::regex_error` is thrown during regex construction.
