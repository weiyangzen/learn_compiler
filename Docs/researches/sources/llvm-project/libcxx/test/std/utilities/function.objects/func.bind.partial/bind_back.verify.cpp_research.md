# Research: sources/llvm-project/libcxx/test/std/utilities/function.objects/func.bind.partial/bind_back.verify.cpp

## Purpose
Negative compile test for `std::bind_back` mandates and constexpr behavior.

## Important APIs/Data Structures
The file uses `std::bind_back`, a constexpr `pass` function, the template function `do_nothing` from `types.h`, and local callables with deleted constructors or move operations.

## Control Flow
`test` intentionally forms invalid bind_back expressions: a non-constexpr wrapper result used in a static assertion, binding an unresolved function template, failing constructibility from the supplied callable, and failing move constructibility of stored state. Each case is paired with expected diagnostics.

## Dependencies
Direct includes are `<functional>`, `"types.h"`, which keep the test focused on the named standard facility and the libc++ test support macros/helpers that appear in the source.

## Integration Points
This guards libc++ constraint diagnostics for the C++23 partial-application API.

## Risks
If constraints are too loose, bad wrappers instantiate later with confusing errors; if too strict, valid partial application use cases may be rejected.

## Test/Build Signals
Lit/build annotations: `UNSUPPORTED: c++03, c++11, c++14, c++17, c++20`. This is a negative compile test using `expected-error` comments; success means the compiler rejects the marked constructs with the expected diagnostics.
