# Research: sources/llvm-project/libcxx/test/support/propagate_const_helpers.h

## Purpose
Provides pointer-like fixture types for testing `std::experimental::propagate_const` and related const-propagating wrapper behavior.

## Important APIs/Data Structures
Fixtures include `X`, implicit pointer-conversion variants, `ExplicitX`, `MoveConstructibleFromX`, `ExplicitMoveConstructibleFromX`, `CopyConstructibleFromX`, and `ExplicitCopyConstructibleFromX`. Each stores an `int` and exposes `operator*`, `get`, and `operator->`.

## Control Flow
Each type returns pointers or references to its internal integer. Conversion and construction variants differ only in implicitness and source category.

## Dependencies
The file is self-contained but relies on C++11 `constexpr` capabilities in consumers.

## Integration Points
Used by propagate-const tests to verify dereference, member access, conversion, and constructor explicitness handling.

## Risks
There are no include guards in the displayed file, so repeated inclusion could redefine the fixture types if a consumer includes it multiple times.

## Test/Build Signals
Compile-time overload and constructibility checks in consuming tests provide the primary signal.
