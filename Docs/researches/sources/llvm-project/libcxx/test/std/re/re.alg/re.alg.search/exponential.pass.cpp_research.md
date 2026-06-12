# Research: sources/llvm-project/libcxx/test/std/re/re.alg/re.alg.search/exponential.pass.cpp

## Purpose
Regression test for exponential-time regex search behavior. It checks that a known adversarial `(a+)+b` pattern against a long all-`a` input is rejected by libc++'s complexity guard instead of hanging.

## Important APIs/Data Structures
`std::regex_search`, `std::regex`, `std::regex_error`, `std::regex_constants::error_complexity`, `std::string`, and `LIBCPP_ASSERT` are the important APIs and test hooks.

## Control Flow
With exceptions enabled, `main` constructs a large input string, attempts to search with the nested-quantifier pattern, expects a `std::regex_error`, and asserts that the error code is `error_complexity`. The test calls `assert(false)` if the search unexpectedly returns normally.

## Dependencies
Includes <regex>, <cassert>, "test_macros.h". The behavior is libc++-specific enough to use `LIBCPP_ASSERT` for the exact error-code expectation.

## Integration Points
The test targets the interaction between parser output, the backtracking executor, and the implementation's pre-set complexity limit. It is a guardrail for performance and denial-of-service behavior in the public regex algorithm.

## Risks
Changing the complexity limit or executor strategy can make the test either fail to throw or throw a different error. If the guard is weakened, the test may become very slow; if it is too strict, valid expressions could be rejected elsewhere.

## Test/Build Signals
lit directives: UNSUPPORTED: no-exceptions; UNSUPPORTED: c++03; runtime libc++ `.pass.cpp` test using `assert` checks; exception support affects execution; standard-version guards are part of the expected build matrix.
