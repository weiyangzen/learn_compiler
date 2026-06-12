# Research: sources/llvm-project/clang-tools-extra/clang-tidy/mpi/TypeMismatchCheck.cpp

## Purpose
Implements `mpi-type-mismatch`, checking that MPI buffer element types match standard MPI datatype arguments.

## Important APIs/Data Structures
Important helpers map builtin, C complex, C++ `std::complex`, and fixed-width typedef types to MPI datatype names. `argumentType` dereferences pointer/array buffer arguments, and `checkArguments` performs pair validation.

## Control Flow
The matcher binds all calls. `check` filters MPI calls via `MPIFunctionClassifier`, collects buffer/datatype pairs by MPI call category, skips null, `MPI_IN_PLACE`, nonstandard datatypes, and void pointers, then diagnoses mismatches.

## Dependencies
Depends on clang AST types, AST matchers, lexer/tooling text extraction, LLVM `StringSet`/`StringMap`, and MPI function classification.

## Integration Points
Integrated in the MPI module as `mpi-type-mismatch` with classifier reset at translation-unit end.

## Risks
Risks include textual datatype extraction, user-defined/custom MPI datatypes intentionally skipped, platform-specific builtin signedness, and incomplete handling of typedef aliases beyond fixed-width names.

## Test/Build Signals
Tests should cover all standard datatype groups, complex types, fixed-width typedefs, collectives, point-to-point calls, null/void/custom skips, and mismatched diagnostics.
