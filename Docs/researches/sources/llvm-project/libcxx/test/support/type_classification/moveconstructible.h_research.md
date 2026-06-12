# Research: sources/llvm-project/libcxx/test/support/type_classification/moveconstructible.h

## Purpose
Provides focused fixtures for move constructible and move assignable classifications.

## Important APIs/Data Structures
HasDefaultOps, CustomMoveCtor, MoveOnly, CustomMoveAssign, DeletedMoveCtor, ImplicitlyDeletedMoveCtor, DeletedMoveAssign, ImplicitlyDeletedMoveAssign, MemberLvalueReference, MemberRvalueReference, NonMovable, DerivedFromNonMovable, HasANonMovable.

## Control Flow
Special members are defaulted, deleted, or declared to create specific move/copy properties. Member composition tests implicit deletion behavior.

## Dependencies
Core C++ only; no support header includes beyond the guard.

## Integration Points
Used by concepts and type-trait tests checking move_constructible, movable, assignable, and reference-member behavior.

## Risks
Declared-but-undefined constructors are intended for unevaluated checks. Accidentally adding definitions or default constructors can change trait results.

## Test/Build Signals
Downstream compile-time checks provide the test signal.
