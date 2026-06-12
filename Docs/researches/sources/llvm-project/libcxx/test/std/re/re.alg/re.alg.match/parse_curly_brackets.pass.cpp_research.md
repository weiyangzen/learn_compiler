# Research: sources/llvm-project/libcxx/test/std/re/re.alg/re.alg.match/parse_curly_brackets.pass.cpp

## Purpose
This regression test for PR16135 verifies that escaped curly braces are parsed as literal braces, not quantifier syntax, across several regex grammar modes.

## Important APIs/Data Structures
The file uses `std::regex`, `std::smatch`, `std::regex_match`, `std::string`, and syntax options default ECMAScript, `std::regex::extended`, `std::regex::awk`, and `std::regex::egrep`.

## Control Flow
Four helper functions, `test1` through `test4`, construct the same pattern string `\\{a\\}`, target string `{a}`, and grammar-specific regex. Each asserts that the target fully matches. `main` calls the four helpers in order.

## Dependencies
The file includes `<string>`, `<regex>`, `<cassert>`, and `test_macros.h`. It has no external test data and no exception-specific requirement.

## Integration Points
The test integrates with the regex parser's tokenization of escaped `{` and `}`. It protects behavior shared by `regex_match` and any code path that relies on grammar-specific recognition of bounded repetition.

## Risks
A parser refactor can accidentally classify escaped braces as quantifier delimiters, especially in grammars where `{m,n}` repetition is legal. Such a bug would often appear during construction or as a failed literal match.

## Test/Build Signals
This runtime `.pass.cpp` test passes when all four grammar modes accept the escaped-brace regex and match `{a}` as an exact full string.
