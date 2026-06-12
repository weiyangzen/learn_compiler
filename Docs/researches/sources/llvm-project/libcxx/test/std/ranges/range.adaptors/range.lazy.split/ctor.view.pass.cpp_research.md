# Research: sources/llvm-project/libcxx/test/std/ranges/range.adaptors/range.lazy.split/ctor.view.pass.cpp

## Purpose
Tests direct construction of `lazy_split_view` from a base view and pattern view.

## Important APIs/Data Structures
Defines `ViewWithCounting` and uses `CopyableView`, `InputView`, and `ForwardTinyView` from local helpers; checks explicitness through `test_convertible` and `TEST_STD_VER`.

## Control Flow
The test constructs forward-view and input-view/tiny-pattern split views, then verifies lvalue arguments are copied into parameters and moved into storage while rvalues are moved once.

## Dependencies
Depends on `<ranges>`, `<string_view>`, `<utility>`, assertions, `test_convertible.h`, and local `types.h`.

## Integration Points
Integrates the core two-view storage constructor with C++23 explicitness wording.

## Risks
Risks include extra copies, missed moves, accepting implicit conversion in C++23, or rejecting the input-view plus tiny-pattern valid case.

## Test/Build Signals
Unsupported before C++20; runtime and constexpr checks are used.
