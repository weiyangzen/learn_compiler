# Research: sources/llvm-project/libcxx/test/std/language.support/support.exception/uncaught/uncaught_exeption.depr_in_cxx17.verify.cpp

## purpose
- Verify test confirming `std::uncaught_exception` is diagnosed as deprecated in C++17-and-later modes when the removed API is enabled.

## important APIs/data structures
- Standard APIs used directly: `uncaught_exception`.
- Included headers and harness files: `<exception>`.

## control flow
- The file intentionally forms invalid or warning-producing code and is judged by `expected-error`, `expected-warning`, or `expected-no-diagnostics` annotations.
- Runtime behavior is secondary or absent; the compiler diagnostic stream is the control-flow outcome.

## dependencies
- Direct dependencies are `<exception>`.
- Lit/test directives: `UNSUPPORTED: c++03, c++11, c++14`; `ADDITIONAL_COMPILE_FLAGS: -D_LIBCPP_ENABLE_CXX20_REMOVED_UNCAUGHT_EXCEPTION`.

## integration points
- Integrates as a language-support conformance node in the libc++ lit test tree.

## risks
- Diagnostic wording and availability can be compiler-sensitive.
- A failed verify test may indicate either a library contract regression or a changed compiler diagnostic.

## test/build signals
- Expected signal is compiler diagnostic verification with 0 expected errors, 1 expected warnings, and 0 expected-no-diagnostics markers.
- Build matrix constraints: `UNSUPPORTED: c++03, c++11, c++14`; `ADDITIONAL_COMPILE_FLAGS: -D_LIBCPP_ENABLE_CXX20_REMOVED_UNCAUGHT_EXCEPTION`.
