# Research: sources/llvm-project/libcxx/test/libcxx/utilities/format/no_specializations.verify.cpp

## Purpose

This verify test checks that libc++ diagnoses user specializations of `std::basic_format_arg`, as required by the format specification. It is a negative compile-time test rather than a runtime test.

## Important APIs/Data Structures

The file includes `<format>`, declares a local `struct S`, and attempts an explicit specialization declaration `template <> class std::basic_format_arg<S>;`. The expected diagnostic is `cannot be specialized`.

## Control Flow

There is no runtime control flow. The test either expects no diagnostics when the compiler lacks `-Winvalid-specialization`, or expects a compile-time error when that warning/diagnostic facility is available.

## Dependencies

The file depends on C++20 `<format>` support and Clang-style `__has_warning("-Winvalid-specialization")`. It is lit-gated as unsupported for C++03, C++11, C++14, and C++17.

## Integration Points

This test validates libc++'s use of implementation attributes or compiler hooks that mark `basic_format_arg` as not user-specializable. It protects the public format API boundary specified by `[format.arg]/2`.

## Risks

Diagnostic spelling is compiler-sensitive. The fallback `expected-no-diagnostics` branch means non-supporting compilers do not validate the specialization ban in this test. Changes to how libc++ expresses the ban must preserve the expected verify output for supporting compilers.

## Test/Build Signals

The expected signal under a supporting Clang configuration is one verify-matched error on the attempted specialization. Under compilers without the warning facility, the expected signal is no diagnostics.
