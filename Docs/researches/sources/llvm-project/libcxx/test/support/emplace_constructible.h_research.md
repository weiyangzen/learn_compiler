# Research: sources/llvm-project/libcxx/test/support/emplace_constructible.h

## Purpose
Defines value wrappers with controlled emplace construction, move insertion, move assignment, and assignment-from-value behavior for container and optional-like tests.

## Important APIs/data structures
`EmplaceConstructible<T>` is constructible from `T` but non-copyable. `EmplaceConstructibleAndMoveInsertable<T>` adds move construction and increments a `copied` counter. `EmplaceConstructibleAndMoveable<T>` adds noexcept move construction and move assignment with `copied` and `assigned` counters. `EmplaceConstructibleMoveableAndAssignable<T>` also supports assignment from `T`.

## Control flow
Constructors store the supplied value. Move constructors move the stored value and derive the destination `copied` count from the source. Move assignments copy the source `copied` count, increment `assigned`, and move the value. Assignment from `T` updates the value and increments `assigned`.

## Dependencies
Requires C++11 and `test_macros.h`.

## Integration points
Used by tests for emplacement, insertion, reallocation, and assignment behavior where element movement and assignment must be observable.

## Risks
Counter names are historical: `copied` is incremented by move construction, not copy construction. Tests must interpret it as a move-construction count.

## Test/build signals
Compile-time constraints validate non-copyability and move support. Runtime or constexpr checks inspect `value`, `copied`, and `assigned` after container operations.
