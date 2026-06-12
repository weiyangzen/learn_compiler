# Research: sources/llvm-project/libcxx/test/std/utilities/charconv/charconv.from.chars/integral.bool.verify.cpp

## Purpose
This compile-time test verifies that `std::from_chars` integral overloads are deleted for `bool`. The standard integral overload set excludes `bool`, and both default-base and explicit-base forms should be rejected.

## Important APIs/Data Structures
The targeted API is `from_chars(const char*, const char*, Integral&, int base = 10)`. The file uses `std::from_chars`, a character buffer, a `bool` lvalue, and expected diagnostics for calls to deleted functions.

## Control Flow
`main` prepares `"01001"` and calls `from_chars` into `bool` twice: once with the default base and once with base 16. Both calls are annotated with `expected-error`.

## Dependencies
The file includes `<charconv>` only. Diagnostic success depends on libc++ deleting or disabling the bool overload in a way that Clang reports as a deleted function call.

## Integration Points
This test guards overload availability for `charconv` integral parsing and prevents accidental acceptance of `bool&` through template broadening.

## Risks
The test is diagnostic-sensitive. It does not validate behavior for other integral types; those are covered by runtime integral tests.

## Test/Build Signals
The `.verify.cpp` file passes when compilation fails at both annotated calls. It is disabled before C++17.
