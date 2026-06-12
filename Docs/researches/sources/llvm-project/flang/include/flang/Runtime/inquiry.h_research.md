# Research: sources/llvm-project/flang/include/flang/Runtime/inquiry.h

## Purpose
Declares runtime APIs for array inquiry intrinsics that inspect bounds, shape, and size from descriptors.

## Important APIs/Data Structures
- `LboundDim`, `Lbound`, `Shape`, `Size`, `SizeDim`, and `Ubound`.
- `Descriptor` represents the queried array.
- Result arguments are either scalar `std::int64_t` returns or caller-provided `void *result` buffers with a requested integer kind.

## Control Flow
Lowering calls scalar `Dim` forms for a single dimension or vector forms for whole-array inquiries. Runtime reads descriptor rank, bounds, and extents and writes results in the requested integer kind.

## Dependencies
Includes `entry-names.h` and `<cinttypes>`.

## Integration Points
Used for Fortran `LBOUND`, `UBOUND`, `SHAPE`, and `SIZE` intrinsics. These APIs integrate with descriptor construction and assumed-size handling elsewhere in the runtime.

## Risks
Dimension numbering, rank checks, assumed-size arrays, and integer kind conversion are the main correctness risks. The `void *result` interface relies on lowering passing storage with the correct size and alignment for `kind`.

## Test/Build Signals
Tests should cover scalars, arrays of multiple ranks, nondefault lower bounds, zero extents, assumed-size arrays where permitted, invalid dimension diagnostics, and integer kind variants.
