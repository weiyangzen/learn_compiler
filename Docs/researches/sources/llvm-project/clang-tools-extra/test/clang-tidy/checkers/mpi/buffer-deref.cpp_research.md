# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/mpi/buffer-deref.cpp

## Purpose
This file tests the `mpi-buffer-deref` clang-tidy checker, which detects MPI buffer arguments whose pointer or array dereference depth does not match the selected MPI datatype.

## Important APIs/Data Structures
The file includes `mpimock.h` and uses `MPI_Send` with `MPI_CHAR`, `MPI_UNSIGNED`, `MPI_SHORT`, `MPI_C_LONG_DOUBLE_COMPLEX`, and `MPI_CXX_FLOAT_COMPLEX`. Buffer shapes include pointers, pointer-to-pointer, multidimensional arrays, arrays of pointers, and `std::complex<float>` pointer arrays.

## Control Flow
`negativeTests` passes insufficiently dereferenced buffers and expects warnings that describe paths such as `pointer->pointer`, `array->array`, and `pointer->array->array->pointer`. `positiveTests` passes correctly dereferenced scalar pointers, array rows, pointer-array elements, raw arrays, and `&array` cases that still point to the beginning of the array.

## Dependencies
The test requires the static analyzer (`REQUIRES: static-analyzer`), `%check_clang_tidy`, the `mpi-buffer-deref` check, and the MPI mock include path.

## Integration Points
It integrates with MPI call recognition, buffer argument analysis, pointer/array type traversal, and diagnostics that describe dereference chains.

## Risks
A regression may either miss dangerously under-dereferenced buffers or flag valid array-to-pointer and `&array` idioms. Complex C and C++ complex datatypes add type-shape risk.

## Test/Build Signals
The RUN line executes the checker with the mock MPI header. Expected warnings are only in `negativeTests`; `positiveTests` is a no-diagnostic block.
