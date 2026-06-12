# Research: sources/llvm-project/libcxx/test/std/ranges/range.adaptors/range.lazy.split/base.pass.cpp

## Purpose
Tests `lazy_split_view::base()` overloads for copyable and move-only base views.

## Important APIs/Data Structures
Defines `MoveOnlyView`, `ViewWithInitTracking`, and `CanCallBase`; uses `ForwardView` from local `types.h` as the pattern.

## Control Flow
The test proves lvalue and const lvalue `base()` copy for copyable views, rvalue `base()` moves for non-const views, const rvalue copies, and move-only bases only expose rvalue `base()`.

## Dependencies
Depends on `<ranges>`, `<string_view>`, `<utility>`, assertions, and local `types.h`.

## Integration Points
Integrates base storage accessor constraints with split view ownership semantics.

## Risks
Risks include exposing lvalue `base()` for move-only views or returning a base initialized through the wrong copy/move path.

## Test/Build Signals
Unsupported before C++20; runtime and constexpr assertions are used.
