# Research: sources/gcc/libgfortran/generated/spread_c4.c

## Purpose
Implements the `SPREAD` intrinsic for `GFC_COMPLEX_4` inputs, covering both array and scalar sources. It constructs a result descriptor with one additional dimension and populates that dimension with repeated source values.

## Important APIs/data structures
Defines `spread_c4` and `spread_scalar_c4`, both centered on `gfc_array_c4` descriptors and `GFC_COMPLEX_4` scalar data. It uses descriptor rank/extent/stride accessors, `GFC_DIMENSION_SET`, `xmallocarray`, `runtime_error`, and `compile_options.bounds_check`.

## Control flow
The main function computes the destination rank, validates `along`, and either allocates `ret` or checks a preexisting descriptor for consistency. It then walks the source descriptor with explicit counters, and for each source element writes `ncopies` duplicates spaced by the inserted-dimension stride; the scalar helper handles the one-dimensional scalar case directly.

## Dependencies
Depends on `libgfortran.h`, includes `<string.h>`, and is built only when `HAVE_GFC_COMPLEX_4` is defined. The implementation is otherwise self-contained inside this generated file.

## Integration points
This is the complex(kind=4) member of the generated libgfortran `SPREAD` family. It is used by lowered intrinsic calls that need to spread a complex(kind=4) array or scalar across a new dimension.

## Risks
The code assumes the descriptor ABI is correct and can silently rely on it when bounds checking is off. Inserted-dimension stride computation and zero-sized extent handling are the most important areas to validate during runtime testing.

## Test/build signals
The structure is consistent with the generic spread template used by libgfortran. No tests are embedded here, so the practical signals are successful guarded builds and `SPREAD` regression cases for complex(kind=4), including scalar-source lowering.
