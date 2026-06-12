# Research: sources/gcc/libstdc++-v3/testsuite/std/concepts/concepts.callable/invocable.cc

## Purpose
Exercises the `std::invocable` concept across plain callables, member pointers, and overloaded functors.

## Important APIs/Data Structures
The important API is `std::invocable`; the test data consists of function types, function pointers, member-object and member-function pointers, plus the local functor `F` and incomplete type `A`.

## Control Flow
A sequence of `static_assert`s encodes both positive and negative cases so the translation unit either compiles or rejects a broken `std::invocable` implementation.

## Dependencies
It only depends on `<concepts>` and the `c++20` compile directive.

## Integration Points
This file validates the callable concept layer that higher-level concepts such as `relation` build on.

## Risks
Coverage is type-system centric and intentionally minimal at runtime, so ABI or codegen issues would not appear here.

## Test/Build Signals
Compile success with all `static_assert`s satisfied is the full test signal.
