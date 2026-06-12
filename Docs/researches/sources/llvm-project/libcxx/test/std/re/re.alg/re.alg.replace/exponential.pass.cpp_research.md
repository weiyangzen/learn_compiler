# Research: sources/llvm-project/libcxx/test/std/re/re.alg/re.alg.replace/exponential.pass.cpp

## Purpose
This test verifies that `std::regex_replace` also respects libc++'s regex complexity guard. A replacement operation driven by a catastrophic pattern must throw `std::regex_error` with `error_complexity`.

## Important APIs/Data Structures
The file uses `std::regex_replace`, `std::regex`, `std::string`, `std::regex_error`, `std::regex_constants::format_sed`, and `std::regex_constants::error_complexity`.

## Control Flow
`main` constructs a pathological optional-`a` pattern and attempts to replace a twenty-character `a` string with `123-&` under sed formatting. If replacement returns, `LIBCPP_ASSERT(false)` marks an unexpected path; the expected path catches `std::regex_error` and checks its code.

## Dependencies
The file includes `<regex>`, `<cassert>`, and `test_macros.h`. It is marked `UNSUPPORTED: no-exceptions` because success depends on catching the thrown exception.

## Integration Points
It integrates the `regex_replace` algorithm with the same internal matching engine and complexity accounting tested by `regex_match`.

## Risks
If `regex_replace` wraps or suppresses regex execution errors, this test would fail. If complexity thresholds are too loose, the test can take excessive time instead of throwing promptly.

## Test/Build Signals
This runtime `.pass.cpp` test passes when replacement detects excessive regex work and throws `error_complexity` before producing a replacement string.
