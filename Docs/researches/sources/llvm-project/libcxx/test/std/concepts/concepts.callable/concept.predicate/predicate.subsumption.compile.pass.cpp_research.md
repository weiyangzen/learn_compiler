# Research: sources/llvm-project/libcxx/test/std/concepts/concepts.callable/concept.predicate/predicate.subsumption.compile.pass.cpp

## Purpose
This file verifies that `std::predicate` properly subsumes `std::regular_invocable` in constrained overload resolution.

## Important APIs/Data Structures
It uses abbreviated constrained function parameters with `std::regular_invocable auto` and a template constrained by `std::predicate<F>`.

## Control Flow
Two overloads of `check_subsumption` return different values. A lambda returning `void` should match only `regular_invocable` and yield false; a lambda returning `true` should match the more constrained `predicate` overload and yield true.

## Dependencies
The only include is `<concepts>`. The file is unsupported before C++20.

## Integration Points
This test checks concept ordering behavior, which matters for user overload sets using libc++ concepts in constraints.

## Risks
If `predicate` is implemented as an unrelated expression rather than a refinement of `regular_invocable`, simple predicate checks may pass while overload ordering breaks.

## Test/Build Signals
Compile-time `static_assert`s on overload selection are the success signal.
