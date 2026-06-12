# Research: sources/llvm-project/libcxx/test/std/re/re.alg/re.alg.search/lookahead.pass.cpp

## Purpose
Regression test for PR11118, checking that positive lookahead for beginning-of-sequence does not spuriously match after the engine has advanced into the input.

## Important APIs/Data Structures
Uses `std::regex_search` with default ECMAScript `std::regex` patterns `(?=^)b` and `a(?=^)b` against `ab`.

## Control Flow
`main` performs two negative assertions. Both patterns would only succeed if the `^` assertion inside lookahead were evaluated against the wrong current position.

## Dependencies
Includes <regex>, <cassert>, "test_macros.h". It relies on the ECMAScript assertion parser and matcher support for lookahead.

## Integration Points
The file links lookahead assertion execution to the search loop's current-position and beginning-of-input bookkeeping. It is narrow but important for zero-width assertion correctness.

## Risks
Lookahead is zero-width and can easily see stale anchor state during search retries. A regression would allow impossible anchored lookaheads to match and could corrupt capture/backtracking behavior in larger patterns.

## Test/Build Signals
runtime libc++ `.pass.cpp` test using `assert` checks.
