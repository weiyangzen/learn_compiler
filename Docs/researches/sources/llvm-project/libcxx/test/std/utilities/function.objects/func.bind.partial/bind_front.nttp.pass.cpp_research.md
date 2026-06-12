# Research: sources/llvm-project/libcxx/test/std/utilities/function.objects/func.bind.partial/bind_front.nttp.pass.cpp

## Purpose
Tests the C++26 non-type-template-parameter overload `std::bind_front<f>(args...)`, where the callable is supplied as a template argument and bound arguments are prepended.

## Important APIs/Data Structures
Important APIs and helpers are `std::bind_front<auto>`, `MakeTuple`, `Elem`, `CopyMoveInfo`, `MaybeNoexceptFn`, `Tag`, `TEST_LIBCPP_REQUIRE_SEMIREGULAR`, tuple assertions, concepts, and type traits.

## Control Flow
Constexpr helper groups cover empty and non-empty bindings, edge cases such as member pointers and references, argument forwarding through different wrapper cv/ref categories, and return-type preservation. `main` executes and statically validates the combined `test`.

## Dependencies
Direct includes are `<functional>`, `<cassert>`, `<concepts>`, `<tuple>`, `<type_traits>`, `<utility>`, `"test_macros.h"`, `"types.h"`, which keep the test focused on the named standard facility and the libc++ test support macros/helpers that appear in the source.

## Integration Points
The test links future standard bind-front syntax to existing libc++ call-wrapper storage, perfect forwarding, semiregularity, noexcept, and constexpr machinery.

## Risks
Risks include mishandling the NTTP callable, accepting null pointer/member pointer callables, reversing bound and call-time argument order, or losing cv/ref-qualified call behavior.

## Test/Build Signals
Lit/build annotations: `REQUIRES: std-at-least-c++26`. Runtime `assert` checks and compile-time `static_assert`/`ASSERT_SAME_TYPE` checks are the primary pass signals.
