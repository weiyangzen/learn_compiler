# Research: sources/llvm-project/bolt/test/runtime/Inputs/fptr.c

## Purpose
This input fixture checks that code and data references to a function pointer expression are updated consistently after BOLT rewriting.

## Important APIs and Data Structures
The relevant symbol is `main`; `Global`, `Local`, and `Local2` store `main`'s address plus a large offset using slightly different C expressions.

## Control Flow
At runtime it prints all three computed addresses. Parent tests compare output before and after BOLT to ensure relocation updates agree.

## Dependencies
It depends on C compilation, function-address relocations, and standard I/O.

## Integration Points
It integrates with BOLT relocation/runtime tests that validate updated references to moved functions.

## Risks
The arithmetic intentionally uses a large offset; type or compiler changes could affect relocation forms and therefore parent expectations.

## Test/Build Signals
Signals are parent-test comparisons showing the three printed values are equal and remain valid after rewriting.
