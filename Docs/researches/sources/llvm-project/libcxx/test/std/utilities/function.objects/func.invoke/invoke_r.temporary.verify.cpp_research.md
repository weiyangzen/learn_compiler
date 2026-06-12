# Research: sources/llvm-project/libcxx/test/std/utilities/function.objects/func.invoke/invoke_r.temporary.verify.cpp

## Purpose
Documents and negative-tests the intended diagnostic for `std::invoke_r` returning a reference bound to a temporary.

## Important APIs/Data Structures
The target API is `std::invoke_r<int&&>` applied to a lambda returning `int`; the source comment notes the desired `reference_converts_from_temporary`-based diagnostic.

## Control Flow
Function `f` invokes `std::invoke_r<int&&>(func)` and marks the line with an expected error. The whole file is currently marked `XFAIL: *`, acknowledging that libc++ cannot diagnose it yet.

## Dependencies
Direct includes are `<functional>`, `<cassert>`, `"test_macros.h"`, which keep the test focused on the named standard facility and the libc++ test support macros/helpers that appear in the source.

## Integration Points
This is a forward-looking conformance hook for C++23 invoke_r safety once the missing trait support is implemented.

## Risks
The xfail can hide changes in diagnostic behavior; when the library gains the needed trait, the test must be revisited so the expected failure becomes enforced coverage.

## Test/Build Signals
Lit/build annotations: `UNSUPPORTED: c++03, c++11, c++14, c++17, c++20`; `XFAIL: *`. This is a negative compile test using `expected-error` comments; success means the compiler rejects the marked constructs with the expected diagnostics.
