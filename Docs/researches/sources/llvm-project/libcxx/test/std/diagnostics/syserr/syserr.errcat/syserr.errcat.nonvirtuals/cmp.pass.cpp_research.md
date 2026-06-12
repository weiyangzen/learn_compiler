# Research: sources/llvm-project/libcxx/test/std/diagnostics/syserr/syserr.errcat/syserr.errcat.nonvirtuals/cmp.pass.cpp

## Purpose
This libc++ conformance test exercises <system_error>; class error_category; strong_ordering operator<=>(const error_category& rhs) const noexcept; for system_error diagnostics support. It checks that the public API compiles and that the specified observable behavior matches the standard-library contract.

## Important APIs/data structures
Primary APIs/data structures: `std::error_category`, `std::strong_ordering`, `std::generic_category`, `std::system_category`, `std::strong_ordering::equal`, `std::strong_ordering::less`, `std::strong_ordering::greater`, `std::error_code`, `std::error_condition`, `std::system_error`, `std::errc`, `error_category`. Standard headers under test or support: `<system_error>`, `<cassert>`.

## Control flow
Execution enters `main`, constructs the API objects under test, performs operations, and returns 0 after assertions; the source has 1 brace-delimited blocks. Runtime checks use 2 `assert` call(s).

## Dependencies
Includes: <system_error>, <cassert>, "test_macros.h", "test_comparisons.h". Local test helpers are part of the source-level dependency surface: "test_macros.h", "test_comparisons.h". Lit directives: UNSUPPORTED: c++03, c++11, c++14, c++17.

## Integration points
Integrated as a libc++ `system_error diagnostics support` test under `test/std`, so lit discovers it through the directory structure and applies libc++ compile/link substitutions. `test_macros.h` connects the file to libc++ feature macros and portability shims used by the broader test suite.

## Risks
System-error tests must distinguish portable semantic guarantees from platform-specific category messages or error numbers.

## Test/build signals
Lit/build directives: UNSUPPORTED: c++03, c++11, c++14, c++17. Runtime signal: 2 `assert` call(s) must hold when the compiled test is run.
