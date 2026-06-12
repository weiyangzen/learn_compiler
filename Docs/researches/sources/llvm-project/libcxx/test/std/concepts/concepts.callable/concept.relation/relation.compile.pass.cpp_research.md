# Research: sources/llvm-project/libcxx/test/std/concepts/concepts.callable/concept.relation/relation.compile.pass.cpp

## Purpose
This compile test verifies `std::relation<F, T, U>` concept satisfaction for homogeneous and heterogeneous binary predicates.

## Important APIs/Data Structures
The main API is `std::relation`. Local types `S1` and `S2`, plus callable structs `P1` through `P4`, model complete and incomplete overload sets for `(T,T)`, `(T,U)`, `(U,T)`, and `(U,U)`.

## Control Flow
Static assertions accept function signatures and callables that support all required argument combinations, and reject wrong arity, invalid reference binding, and callables missing one or more cross-type overloads.

## Dependencies
The file includes `<concepts>` and is unsupported before C++20.

## Integration Points
`std::relation` is the base concept for `equivalence_relation` and `strict_weak_order`, so this test provides foundational callable concept coverage.

## Risks
The test cannot check mathematical relation laws; it checks syntactic predicate availability. Missing heterogeneous overload requirements are the key detectable risk.

## Test/Build Signals
Compile-time `static_assert` results are the only signal.
