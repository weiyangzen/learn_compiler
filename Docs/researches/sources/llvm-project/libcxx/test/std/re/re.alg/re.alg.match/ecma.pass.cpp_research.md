# Research: sources/llvm-project/libcxx/test/std/re/re.alg/re.alg.match/ecma.pass.cpp

## Purpose
This test validates `std::regex_match` in the default ECMAScript grammar. It ensures full-string semantics, captures, bracket expressions, assertions, escapes, and wide-character overloads behave as expected under ECMAScript parsing.

## Important APIs/Data Structures
The file uses `std::regex_match`, `std::regex`, `std::wregex`, `std::cmatch`, `std::wcmatch`, and iterator-based `std::match_results`. Grammar and flag coverage includes default ECMAScript, `nosubs`, `match_continuous`, and several character escape forms such as `\\d`, `\\W`, and escaped literal text.

## Control Flow
`main` runs many independent scoped assertions. Cases cover literals, failed full matches, `^` and `$`, repetition, nested captures, counted repetition, alternation precedence for LWG 2273, character classes, NUL-containing ranges, lookahead nonmatches, escaped dollar/underscore text, wchar mirrors, and a custom bidirectional iterator overload.

## Dependencies
It includes `<regex>`, `<cassert>`, `test_macros.h`, and `test_iterators.h`. All assertions are self-contained test data embedded in the file.

## Integration Points
The file exercises the default regex grammar used when `std::regex` is constructed without a syntax option. It provides integration coverage for parser features shared by `regex_match`, `match_results`, `regex_traits`, and iterator adaptor support.

## Risks
Because ECMAScript has different escape and assertion semantics from POSIX grammars, implementation changes can accidentally pass POSIX-style tests while failing here. Embedded NUL and lookahead cases are easy to mishandle in string-length logic.

## Test/Build Signals
This is a runtime `.pass.cpp` test. Passing means the ECMAScript regex engine preserves full-match requirements and produces the expected capture lengths, positions, prefix/suffix state, and wchar behavior.
