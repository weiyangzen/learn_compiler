# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/sizeof-expression.c

## Purpose
This file tests the C and C++ behavior of `bugprone-sizeof-expression` for `sizeof` applied to pointers to aggregate objects and arrays.

## Important APIs and Data Structures
Important constructs include `STRKWD` to share C/C++ spelling, `Array10`, `struct MyStruct`, `TypedefStruct`, pointer typedefs, object variables, array variables, and C++ references.

## Control Flow
The RUN lines execute the same source as C and as C++11-or-later. The test warns on `sizeof(&S)`, `sizeof(&TS)`, pointer typedef variables, and `sizeof(&A10)`, while accepting type operands, `__typeof` type operands, and a C++ reference `sizeof(rS)`.

## Dependencies
It depends on C and C++ parsing, GNU `__typeof`, and the sizeof-expression check's distinction between expression and type operands.

## Integration Points
It integrates cross-language coverage for the pointer-to-aggregate portion of the checker.

## Risks
Risks include warning on type operands, missing typedef pointer variables, or treating C++ references as pointers.

## Test/Build Signals
Signals are successful C and C++ tidy runs and expected pointer-expression warnings only at the marked expression sites.
