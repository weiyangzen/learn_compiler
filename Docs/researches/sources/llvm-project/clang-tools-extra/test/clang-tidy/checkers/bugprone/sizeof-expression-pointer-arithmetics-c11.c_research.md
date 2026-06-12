# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/sizeof-expression-pointer-arithmetics-c11.c

## Purpose
This C11 test validates the pointer-arithmetic subdiagnostic of `bugprone-sizeof-expression` for `_Alignof` expressions.

## Important APIs and Data Structures
Important constructs are a local `alignof` macro mapping to `_Alignof`, `struct S`, `Buffer`, and pointer arithmetic `P + alignof(Buffer)`.

## Control Flow
The function `bad4d` compares a pointer against another pointer plus an alignment value. The checker should warn that the already-scaled byte-like value will be scaled again by pointer arithmetic and emit a note naming `sizeof(struct S)`.

## Dependencies
It depends on C11-or-later `_Alignof` support and the sizeof-expression check's pointer arithmetic analysis.

## Integration Points
It integrates alignment expressions with the same scaling diagnostics used for `sizeof` and `offsetof` in pointer arithmetic.

## Risks
Risks include ignoring `_Alignof` forms or producing misleading notes about the element size being applied by `+`.

## Test/Build Signals
Signals are the warning on `alignof(Buffer)` and the explanatory note about internal pointer scaling.
