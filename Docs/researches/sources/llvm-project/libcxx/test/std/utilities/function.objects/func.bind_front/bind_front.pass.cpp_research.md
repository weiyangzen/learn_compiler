# Research: sources/llvm-project/libcxx/test/std/utilities/function.objects/func.bind_front/bind_front.pass.cpp

## Purpose
Comprehensively tests C++20 `std::bind_front(F, args...)`, where bound arguments are prepended to call-time arguments.

## Important APIs/Data Structures
Important local entities include `CopyMoveInfo`, `is_bind_frontable`, `NotCopyMove`, `NonConstCopyConstructible`, `MoveConstructible`, `MakeTuple`, `Elem`, and callable test types from `callable_types.h`. The target API is `std::bind_front`.

## Control Flow
The single large `test` routine builds wrappers for free functions, lambdas, function objects, member pointers, and move/copy-sensitive arguments. It invokes wrappers through lvalue, const lvalue, rvalue, and const rvalue categories and checks return values, noexcept, SFINAE, and stored-state movement.

## Dependencies
Direct includes are `<functional>`, `<cassert>`, `<concepts>`, `<tuple>`, `<type_traits>`, `<utility>`, `"callable_types.h"`, `"test_macros.h"`, which keep the test focused on the named standard facility and the libc++ test support macros/helpers that appear in the source.

## Integration Points
The file is a broad integration test for libc++ call-wrapper storage, decay, perfect forwarding, constexpr support, and constraints around C++20 partial application.

## Risks
Subtle regressions include over-eager copying, failure to support move-only callables, incorrect member-pointer invocation through `std::invoke`, and call operators being enabled for invalid cv/ref categories.

## Test/Build Signals
Lit/build annotations: `UNSUPPORTED: c++03, c++11, c++14, c++17`. Runtime `assert` checks and compile-time `static_assert`/`ASSERT_SAME_TYPE` checks are the primary pass signals.
