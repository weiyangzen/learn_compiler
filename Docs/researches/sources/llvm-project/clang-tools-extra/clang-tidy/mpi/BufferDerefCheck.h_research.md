# Research: sources/llvm-project/clang-tools-extra/clang-tidy/mpi/BufferDerefCheck.h

## Purpose
Declares the MPI buffer dereference check.

## Important APIs/Data Structures
The class derives from `ClangTidyCheck`, declares matcher/check/end-of-TU hooks, private `checkBuffers`, `IndirectionType`, and optional `MPIFunctionClassifier`.

## Control Flow
The lifecycle lazily constructs the classifier during checks and releases it at translation-unit end.

## Dependencies
Depends on `ClangTidyCheck`, Static Analyzer `MPIFunctionClassifier`, and `<optional>`.

## Integration Points
Integrated with the MPI module under check name `mpi-buffer-deref`.

## Risks
Holding the classifier in optional state makes translation-unit reset important for memory and context correctness.

## Test/Build Signals
Build/test signals include linkage against `clangStaticAnalyzerCheckers` and direct tests of `checkBuffers`-visible MPI patterns.
