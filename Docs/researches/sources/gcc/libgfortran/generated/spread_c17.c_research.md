# Research: sources/gcc/libgfortran/generated/spread_c17.c

## Purpose
Implements the `SPREAD` intrinsic specialization for `GFC_COMPLEX_17` arrays and scalars. It expands the source rank by one and fills the inserted dimension with repeated complex(kind=17) values.

## Important APIs/data structures
The file provides `spread_c17` and `spread_scalar_c17`, using `gfc_array_c17` descriptors and scalar `GFC_COMPLEX_17` values. It relies on descriptor macros, `GFC_DIMENSION_SET`, `xmallocarray`, `runtime_error`, `compile_options.bounds_check`, and definitions from `libgfortran.h`.

## Control flow
The array version validates `along`, computes result metadata, and either allocates the destination or checks an existing descriptor against expected extents. It then iterates over the source with explicit counters and writes `ncopies` duplicates per source element at `rdelta` intervals; the scalar version validates a rank-1 destination and fills it by repeating the single input scalar.

## Dependencies
Depends on `libgfortran.h` plus `<string.h>` and is compiled only when `HAVE_GFC_COMPLEX_17` is available. This makes it a target-specific specialization.

## Integration points
This is one generated element-kind branch of the libgfortran `SPREAD` implementation matrix. It integrates with the runtime descriptor ABI used by the Fortran front end when lowering complex(kind=17) spreads.

## Risks
Because the element kind is unusual, portability and test coverage are likely narrower than for mainstream kinds. Runtime correctness still depends on valid descriptor strides and extents, especially when the destination is preallocated and bounds checking is disabled.

## Test/build signals
The file matches the family template used for other spread specializations. There are no embedded tests, so useful signals are guarded target builds and intrinsic regressions for inserted-dimension handling and scalar spread behavior at this kind.
