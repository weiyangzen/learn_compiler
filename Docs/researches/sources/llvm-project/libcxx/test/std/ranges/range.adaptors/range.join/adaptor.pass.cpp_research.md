# Research: sources/llvm-project/libcxx/test/std/ranges/range.adaptors/range.join/adaptor.pass.cpp

## Purpose
Tests `std::views::join` as a range adaptor object, closure, pipe operand, and composed adaptor.

## Important APIs/Data Structures
Uses `MoveOnlyOuter`, `Foo`, `CanBePiped`, `ForwardCommonInner`, `MoveOnlyOuter`, nested arrays, and `std::ranges::join_view` expected types.

## Control Flow
The test calls `views::join(v)`, pipes `v | views::join`, joins a move-only view, nests joins for three-dimensional arrays, and composes `views::join | views::join`; each path checks type and first/last traversal.

## Dependencies
Depends on `<ranges>`, `<cassert>`, `<type_traits>`, `test_range.h`, and local `types.h`.

## Integration Points
Integrates adaptor closure machinery with `join_view` CTAD, including LWG3474 nested-join behavior.

## Risks
Risks include treating a `join_view` argument as a copy constructor candidate, accepting lvalue move-only views, or losing pipe composition support.

## Test/Build Signals
Unsupported before C++20; runtime and `static_assert(test())` validate behavior.
