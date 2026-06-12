# Research: sources/llvm-project/libcxx/test/std/utilities/function.objects/func.not_fn/not_fn.nttp.pass.cpp

## Purpose
Tests the C++26 NTTP overload `std::not_fn<f>()`, where the negated callable is supplied as a non-type template parameter.

## Important APIs/Data Structures
Important entities include `BooleanTestable`, `FakeBool`, `MaybeNoexceptFn`, `MaybeNoexceptNegation`, helper groups `basic_tests`, `test_perfect_forwarding_call_wrapper`, `test_return_type`, and `std::not_fn<auto>`.

## Control Flow
The tests build negating call wrappers for functions, function objects, member pointers, boolean-testable results, and fake bool-like results. They invoke wrappers under different cv/ref categories, verify return types and logical negation, and check noexcept propagation.

## Dependencies
Direct includes are `<functional>`, `<bit>`, `<cassert>`, `<concepts>`, `<type_traits>`, `<utility>`, `"test_macros.h"`, which keep the test focused on the named standard facility and the libc++ test support macros/helpers that appear in the source.

## Integration Points
This links the new NTTP call-wrapper API to libc++ boolean-testable constraints, INVOKE, perfect forwarding, and call-wrapper semiregularity.

## Risks
Risks include accepting non-negatable results, applying `!` with the wrong value category, not rejecting null pointer callables, or losing noexcept information from the call or negation step.

## Test/Build Signals
Lit/build annotations: `UNSUPPORTED: c++03, c++11, c++14, c++17, c++20, c++23`. Runtime `assert` checks and compile-time `static_assert`/`ASSERT_SAME_TYPE` checks are the primary pass signals.
