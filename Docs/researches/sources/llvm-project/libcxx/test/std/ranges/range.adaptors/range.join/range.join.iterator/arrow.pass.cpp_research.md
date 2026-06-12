# Research: sources/llvm-project/libcxx/test/std/ranges/range.adaptors/range.join/range.join.iterator/arrow.pass.cpp

## Purpose
Tests conditional availability and behavior of `join_view::iterator::operator->`.

## Important APIs/Data Structures
Defines `HasArrow`, move-only arrow-capable input iterators, custom sentinels, `MoveOnlyIterInner`, `arrow_input_iter`, and `ArrowInner`.

## Control Flow
The runtime cases verify arrow access through value views and arrays, reject operator-> when the inner iterator is not copyable or has no arrow, and confirm the operator returns the inner iterator for a custom arrow iterator.

## Dependencies
Depends on `<ranges>`, `<cassert>`, and local `../types.h`.

## Integration Points
Integrates iterator facade behavior with inner iterator capabilities and LWG3500 constraints.

## Risks
Risks include exposing `operator->` for move-only inner iterators, returning a dangling pointer-like object, or hiding arrow access for valid inner iterators.

## Test/Build Signals
Unsupported before C++20; runtime assertions plus `static_assert(HasArrow<...>)` provide signals.
