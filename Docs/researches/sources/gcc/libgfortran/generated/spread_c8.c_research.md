# Research: sources/gcc/libgfortran/generated/spread_c8.c

## Purpose
Implements the `SPREAD` intrinsic specialization for `GFC_COMPLEX_8` sources. It inserts a new dimension into the destination array and repeats each complex(kind=8) source value across that dimension.

## Important APIs/data structures
The file defines `spread_c8` for array sources and `spread_scalar_c8` for scalar sources, using `gfc_array_c8` descriptors and `GFC_COMPLEX_8` scalar values. It depends on descriptor macros, `GFC_DIMENSION_SET`, `xmallocarray`, `runtime_error`, and optional bounds checking through `compile_options.bounds_check`.

## Control flow
`spread_c8` derives the result rank from the source, validates the `along` position, fills or checks the destination descriptor, and then iterates over source elements with explicit counters while writing `ncopies` replicas separated by the inserted-dimension stride. `spread_scalar_c8` handles the simpler scalar case by validating a rank-1 destination and filling it linearly.

## Dependencies
Depends on `libgfortran.h` and `<string.h>`, with compilation gated by `HAVE_GFC_COMPLEX_8`. No external helper beyond the standard runtime support is used.

## Integration points
This is the complex(kind=8) branch of the generated libgfortran spread family. It is invoked by lowered Fortran `SPREAD` operations targeting this element kind.

## Risks
Preallocated destinations can bypass some setup logic, so extent/stride mismatches remain a risk when bounds checking is disabled. Noncontiguous source layouts and large copy counts make the manual traversal path the most important correctness area.

## Test/build signals
The file has the same generated shape as the other spread specializations, which is a positive maintenance signal. There are no local tests, so confidence depends on libgfortran regression coverage for complex(kind=8) spread semantics and successful guarded builds.
