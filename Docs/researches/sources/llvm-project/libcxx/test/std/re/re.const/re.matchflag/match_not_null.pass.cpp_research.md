# Research: sources/llvm-project/libcxx/test/std/re/re.const/re.matchflag/match_not_null.pass.cpp

## Purpose
Tests `match_not_null`, requiring regex algorithms to reject empty matches and continue looking for a non-empty alternative where possible.

## Important APIs/Data Structures
`std::regex_search`, `std::regex_match`, `std::cmatch`, `std::regex`, `std::regex_constants::match_not_null`, `std::regex::extended`, and `std::regex_constants::nosubs` are the key APIs.

## Control Flow
`main` rejects empty `b*` matches against `a`, accepts a minimal non-empty `a*?` match against `aa`, and repeats empty-match rejection for extended grammar and `nosubs`. It also checks that full matching an empty string with `a*` fails under the flag.

## Dependencies
Includes "test_macros.h", <cassert>, <regex>. It uses only runtime assertions.

## Integration Points
The flag affects the executor's treatment of zero-length solutions and the search loop's retry behavior. It must work both with normal submatch storage and with `nosubs`.

## Risks
Rejecting all zero-length candidates without retrying can miss valid non-empty matches; accepting empty candidates violates the flag and can cause iterator loops to stall.

## Test/Build Signals
runtime libc++ `.pass.cpp` test using `assert` checks.
