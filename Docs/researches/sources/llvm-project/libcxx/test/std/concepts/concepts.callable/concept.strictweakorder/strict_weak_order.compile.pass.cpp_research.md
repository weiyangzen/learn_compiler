# Research: sources/llvm-project/libcxx/test/std/concepts/concepts.callable/concept.strictweakorder/strict_weak_order.compile.pass.cpp

## Purpose
This compile test verifies `std::strict_weak_order<F, T, U>` concept satisfaction for representative binary predicate forms.

## Important APIs/Data Structures
The main concept is `std::strict_weak_order`. Local `S1`, `S2`, and callable structs `P1` through `P4` mirror the relation/equivalence tests by varying which overload combinations are available.

## Control Flow
Static assertions accept valid two-argument predicates and member function forms, reject invalid arity and binding, and require the callable to support all homogeneous and heterogeneous argument pairs when `T` and `U` differ.

## Dependencies
The file includes `<concepts>` and is unsupported before C++20.

## Integration Points
It tests the callable comparison concept used by ordered algorithms and associative containers through the public `<concepts>` header.

## Risks
Like other semantic concepts, strict weak ordering laws cannot be checked at compile time. The test focuses on syntactic relation modeling and overload completeness.

## Test/Build Signals
All concept `static_assert`s must compile with expected results.
