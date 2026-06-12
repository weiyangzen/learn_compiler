# Research: sources/llvm-project/libcxx/test/libcxx/utilities/function.objects/func.bind.partial/compose.pass.cpp

## Purpose

This test validates libc++'s private `std::__compose` helper, which creates a callable equivalent to applying one function to the result of another. It focuses on argument forwarding, constexpr behavior, and pointer-to-member integration.

## Important APIs/Data Structures

The API under test is `std::__compose(F1&&, F2&&)` from `<__functional/compose.h>`. Helper function objects `F` and `G` prepend marker `Elem` values into tuples, allowing direct comparison between `c(args...)` and `f(g(args...))`.

## Control Flow

`test()` constructs `F` and `G`, composes them, and checks calls with zero through three arguments. It then composes two member-function pointers and verifies invocation on a temporary object. `main` runs `test()` at runtime and in a `static_assert`.

## Dependencies

The file includes `<__functional/compose.h>`, `<cassert>`, `<tuple>`, and `<utility>`. It is unsupported before C++20.

## Integration Points

`__compose` is a libc++ internal building block for function adapters. The member-function case verifies that composition delegates through invoke-compatible mechanics rather than assuming ordinary function-call syntax.

## Risks

Forwarding errors could reorder, copy, or drop arguments before they reach the inner callable. Pointer-to-member support can break if `__compose` bypasses `std::invoke`-style dispatch. Because the test uses `static_assert`, loss of constexpr support is also caught.

## Test/Build Signals

Passing requires successful compilation, runtime assertions, and constexpr `static_assert(test())`. Failures indicate wrong composition semantics, missing member-function support, or non-constexpr operations in the composed wrapper.
