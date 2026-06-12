# Research: sources/llvm-project/libcxx/test/std/re/re.alg/re.alg.match/exponential.pass.cpp

## Purpose
This test verifies libc++'s complexity guard for `std::regex_match`. It ensures pathological backtracking throws `std::regex_error` with `error_complexity`, while simple large successful matches still complete.

## Important APIs/Data Structures
The key APIs are `std::regex_match`, `std::regex`, `std::regex_error`, `std::regex_constants::error_complexity`, and syntax options `ECMAScript`, `extended`, `egrep`, and `awk`. `std::string` supplies a large input.

## Control Flow
`main` loops over the four supported grammars. The first loop tries a pattern with many optional `a?` atoms followed by required `a` atoms against twenty `a` characters; it expects an exception. The second loop matches a 100000-character string against `a*` and expects success.

## Dependencies
The file includes `<regex>`, `<cassert>`, and `test_macros.h`. It is marked `UNSUPPORTED: no-exceptions` and `UNSUPPORTED: c++03` because it depends on catching `std::regex_error` and modern initializer-list syntax.

## Integration Points
It integrates with the regex executor's backtracking budget and exception path. It also confirms that the guard distinguishes exponential search from linear repetition.

## Risks
Threshold tuning can make this test flaky if the guard depends too directly on platform speed instead of input-size-related work. Overly aggressive guards could reject valid linear matches.

## Test/Build Signals
This runtime `.pass.cpp` test passes only if catastrophic patterns throw `error_complexity` for all listed grammars and the large `a*` cases remain accepted.
