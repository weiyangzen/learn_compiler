# Research: sources/llvm-project/clang-tools-extra/clang-tidy/mpi/TypeMismatchCheck.h

## Purpose
Declares the MPI datatype/buffer mismatch check.

## Important APIs/Data Structures
The class exposes matcher, check, and end-of-TU hooks; private state is an optional `MPIFunctionClassifier`, with `checkArguments` as the validation helper.

## Control Flow
The classifier is lazily initialized from AST context during checking and reset after the translation unit.

## Dependencies
Depends on `ClangTidyCheck`, AST match finder declarations, Static Analyzer MPI classifier, and `<optional>`.

## Integration Points
Integrated under check name `mpi-type-mismatch` by `MPITidyModule.cpp`.

## Risks
The helper signature accepts parallel arrays, so implementation must keep buffer expressions, types, and datatype names aligned.

## Test/Build Signals
Build/test signals include Static Analyzer checker linkage and MPI call-category coverage.
