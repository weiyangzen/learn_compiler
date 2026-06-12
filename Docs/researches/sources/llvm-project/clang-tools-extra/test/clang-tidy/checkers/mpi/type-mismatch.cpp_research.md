# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/mpi/type-mismatch.cpp

## Purpose
This file tests `mpi-type-mismatch`, ensuring the checker reports MPI buffer element types that do not match the MPI datatype argument.

## Important APIs/Data Structures
The file includes `mpimock.h`, calls `MPI_Send`, and uses scalar C types, mocked fixed-width typedefs (`int8_t`, `uint8_t`, `uint16_t`), C complex types, and mocked `std::complex<T>` values. Datatypes under test include `MPI_CHAR`, `MPI_INT`, `MPI_LONG`, `MPI_INT8_T`, `MPI_C_LONG_DOUBLE_COMPLEX`, `MPI_CXX_FLOAT_COMPLEX`, `MPI_UINT8_T`, and `MPI_UINT16_T`.

## Control Flow
Negative test functions group mismatches by target MPI datatype and expect a diagnostic on the buffer argument. `skippedTypesTests` documents cases intentionally skipped: local typedef aliases, macro-wrapped MPI datatypes, and `NULL` buffers. `positiveTests` verifies matching pairs and tolerated signedness for `char`.

## Dependencies
The test requires the static analyzer, `%check_clang_tidy`, the `mpi-type-mismatch` check, and the MPI mock include directory.

## Integration Points
It integrates with MPI call matching, datatype constant recognition, canonical buffer type extraction, typedef/macro skip policy, and complex-number type mapping.

## Risks
The main risk is false positives through typedef or macro expansion where the checker intentionally lacks confidence. Another risk is platform-sensitive signedness of `char`, which the positive section explicitly tolerates.

## Test/Build Signals
Expected `CHECK-MESSAGES` diagnose each mismatch with the source buffer type and MPI datatype spelling. No diagnostics should appear for skipped aliases/macros, `NULL`, or the matching cases in `positiveTests`.
