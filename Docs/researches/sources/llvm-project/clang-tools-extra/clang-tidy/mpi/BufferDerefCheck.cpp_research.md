# Research: sources/llvm-project/clang-tools-extra/clang-tidy/mpi/BufferDerefCheck.cpp

## Purpose
Implements `mpi-buffer-deref`, warning when MPI buffer arguments are passed with too many pointer/array indirections.

## Important APIs/Data Structures
Important APIs are `ento::mpi::MPIFunctionClassifier`, `checkBuffers`, `IndirectionType`, and captured vectors of buffer `Type` and `Expr` pointers.

## Control Flow
The matcher binds every call expression. `check` filters to direct MPI calls, classifies point-to-point and collective functions, collects relevant buffer arguments, then `checkBuffers` walks pointer/array nesting and diagnoses excessive indirection except pointer-to-array cases.

## Dependencies
Depends on clang AST APIs, AST matchers, tooling fix-it text for detecting `MPI_IN_PLACE`, and Static Analyzer MPI function classification.

## Integration Points
Integrated in the MPI clang-tidy module and resets its classifier at translation-unit end.

## Risks
Risks include skipped indirect calls, textual `MPI_IN_PLACE` detection, incomplete MPI classifier coverage, and conservative treatment of arrays/pointers.

## Test/Build Signals
Tests should cover point-to-point, reduce, scatter/gather/alltoall, bcast, null pointers, `MPI_IN_PLACE`, multidimensional arrays, double pointers, and classifier reset behavior.
