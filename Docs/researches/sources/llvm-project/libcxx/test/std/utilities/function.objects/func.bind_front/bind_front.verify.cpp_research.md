# Research: sources/llvm-project/libcxx/test/std/utilities/function.objects/func.bind_front/bind_front.verify.cpp

## Purpose
Negative compile test for C++20 `std::bind_front` invalid construction and constexpr misuse.

## Important APIs/Data Structures
It uses `std::bind_front`, constexpr `pass`, ordinary function `simple`, template `do_nothing`, and `NotMoveConst` with deleted copy/move constructors.

## Control Flow
Function `f` creates invalid wrappers or invalid constant-evaluation contexts and relies on `expected-error` annotations to verify rejection of unresolved templates and non-movable bound objects.

## Dependencies
Direct includes are `<functional>`, which keep the test focused on the named standard facility and the libc++ test support macros/helpers that appear in the source.

## Integration Points
This complements the positive bind-front test by checking constructor constraints and diagnostic behavior.

## Risks
Loose constraints would allow malformed wrappers; overly strict constraints could reject valid callable and argument combinations used in generic code.

## Test/Build Signals
Lit/build annotations: `UNSUPPORTED: c++03, c++11, c++14, c++17`. This is a negative compile test using `expected-error` comments; success means the compiler rejects the marked constructs with the expected diagnostics.
