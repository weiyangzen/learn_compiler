# Research: sources/gcc/libgfortran/m4/matmull.m4

## Purpose
- Generates the logical-array specialization of `MATMUL`, implementing Fortran logical matrix multiplication semantics without BLAS.

## Important APIs/Data Structures
- Operates on `gfc_array_l1` inputs, normalizes logical storage with `GFOR_POINTER_TO_L1`, and writes typed logical results.
- Uses descriptor-derived strides and extents, with rank-1 support handled by zeroing the absent stride.
- Exports `matmul_<rtype_code>` for logical result kinds.

## Control Flow
- Allocates or validates the result descriptor, then derives source/destination strides and logical element widths.
- For each output cell, walks the shared dimension until it finds a pair of true operands, then sets the destination to true and breaks early.
- Outer loops advance across output columns and rows using descriptor strides rather than assuming contiguity.

## Dependencies
- Depends on `libgfortran.h`, `assert.h`, and filename-derived metadata from `iparm.m4`.
- Uses runtime helpers such as `xmallocarray`, `runtime_error`, and logical-pointer normalization macros.

## Integration Points
- Serves as the logical companion to numeric `matmul` generation, producing `generated/matmul_l*.c` style outputs.
- Shares shape-validation conventions with `matmul_internal.m4` but embeds its own Boolean combination kernel.

## Risks
- The early-break Boolean kernel implements a specific logical interpretation of `MATMUL`; any semantic mismatch with Fortran expectations would be systemic across logical kinds.
- Mixed use of byte strides, rank-1 special cases, and logical-kind normalization is easy to regress.
- Unlike numeric `matmul`, there is no BLAS escape hatch, so all performance and correctness rest on this manual loop nest.

## Test/Build Signals
- The early-exit inner loop is a key behavioral signal and should be exercised with rows/columns containing both early and late true pairs.
- Build success confirms logical-kind feature macros and descriptor normalization helpers are available for the configured target.
