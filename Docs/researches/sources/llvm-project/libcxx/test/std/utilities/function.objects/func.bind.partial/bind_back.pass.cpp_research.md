# Research: sources/llvm-project/libcxx/test/std/utilities/function.objects/func.bind.partial/bind_back.pass.cpp

## Purpose
Comprehensively tests C++23 `std::bind_back`, where bound arguments are appended after call-time arguments.

## Important APIs/Data Structures
Important APIs and helpers include `std::bind_back`, `MakeTuple`, `Elem`, `CopyMoveInfo`, `MaybeNoexceptFn`, `Tag`, callable test types from `callable_types.h`, tuple comparison, concepts, and move/copy utilities.

## Control Flow
The file is organized into constexpr helper groups for basic bindings, edge cases, argument passing, callable object cv/ref/value-category behavior, return type, and final `test` orchestration. `main` runs the test at runtime and in constant evaluation where permitted.

## Dependencies
Direct includes are `<functional>`, `<cassert>`, `<concepts>`, `<tuple>`, `<utility>`, `"callable_types.h"`, `"types.h"`, which keep the test focused on the named standard facility and the libc++ test support macros/helpers that appear in the source.

## Integration Points
This exercises libc++ partial application storage, forwarding, noexcept propagation, constexpr support, and invocation through every wrapper cv/ref category.

## Risks
Major risks are argument order inversion, incorrect decay/storage of bound arguments, lost move-only support, bad noexcept calculation, and call operators accepting invalid value categories.

## Test/Build Signals
Lit/build annotations: `UNSUPPORTED: c++03, c++11, c++14, c++17, c++20`. Runtime `assert` checks and compile-time `static_assert`/`ASSERT_SAME_TYPE` checks are the primary pass signals.
