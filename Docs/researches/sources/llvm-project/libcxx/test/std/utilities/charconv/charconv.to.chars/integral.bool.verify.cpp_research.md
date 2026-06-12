# Research: sources/llvm-project/libcxx/test/std/utilities/charconv/charconv.to.chars/integral.bool.verify.cpp

## Purpose

This negative compile test verifies that integral `std::to_chars` overloads do not accept `bool`, as required by the `<charconv>` specification.

## Important APIs/Data Structures

The API under test is `std::to_chars(char*, char*, Integral, int base = 10)`. The file calls it with `false` and a `bool` lvalue and expects both overload resolutions to select a deleted function.

## Control Flow

`main` creates a buffer and a `bool` lvalue, then intentionally makes invalid calls annotated with `expected-error`. The test succeeds when compilation fails in the expected way.

## Dependencies

It includes `<charconv>`. Lit marks C++03, C++11, and C++14 unsupported because `<charconv>` is C++17-and-newer.

## Integration Points

This file sits beside the positive integral `to_chars` coverage. It protects overload constraints so `bool` formatting cannot accidentally become available through integral templates.

## Risks

Allowing `bool` would create ambiguous or undesired textual conventions for a type the standard excludes. Negative tests are sensitive to diagnostic wording, so the expected-error pattern must remain broad enough for supported compilers.

## Test/Build Signals

The correct signal is a verify-mode compile failure matching `call to deleted function` for both calls. Successful compilation would be a test failure.
