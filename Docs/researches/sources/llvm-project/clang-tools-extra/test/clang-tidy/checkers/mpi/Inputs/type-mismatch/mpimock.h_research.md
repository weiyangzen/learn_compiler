# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/mpi/Inputs/type-mismatch/mpimock.h

## Purpose
This header is a lightweight MPI mock used by clang-tidy MPI checker integration tests. It supplies enough typedefs, constants, and function declarations for tests to compile without a real MPI installation.

## Important APIs/Data Structures
The header typedefs MPI handles such as `MPI_Datatype`, `MPI_Comm`, `MPI_Request`, `MPI_Status`, and `MPI_Op` to `int`. It also mocks fixed-width integer typedefs, declares `std::complex<T>`, defines MPI datatype constants including `MPI_CHAR`, `MPI_INT`, `MPI_C_LONG_DOUBLE_COMPLEX`, and `MPI_CXX_FLOAT_COMPLEX`, and declares MPI routines including `MPI_Send`, `MPI_Recv`, `MPI_Isend`, `MPI_Irecv`, `MPI_Wait`, `MPI_Reduce`, and `MPI_Bcast`.

## Control Flow
There is no executable control flow. The file is declarative and guarded by `MPIMOCK_H`.

## Dependencies
The header is standalone and intentionally avoids system MPI headers. It defines `NULL` as `0` for tests that use null MPI buffers.

## Integration Points
It is included by MPI checker tests through `-I %S/Inputs/type-mismatch`. The declarations provide AST-visible MPI function signatures and symbolic datatype names consumed by `mpi-buffer-deref` and `mpi-type-mismatch`.

## Risks
The mock must remain aligned with the subset of MPI APIs the tests inspect. If function signatures or datatype macros drift from checker expectations, tests may stop exercising the intended AST paths.

## Test/Build Signals
Successful dependent tests compile against this header and produce clang-tidy diagnostics without requiring external MPI. The header itself has no RUN line or FileCheck assertions.
