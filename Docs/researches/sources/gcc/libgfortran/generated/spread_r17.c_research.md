# Research: sources/gcc/libgfortran/generated/spread_r17.c

## Purpose
Implements the `SPREAD` intrinsic specialization for `GFC_REAL_17` inputs. It inserts a new result dimension and populates it by replicating each real(kind=17) source element or scalar value.

## Important APIs/data structures
The file defines `spread_r17` and `spread_scalar_r17`, using `gfc_array_r17` descriptors and `GFC_REAL_17` scalar input. It uses descriptor metadata macros, `GFC_DIMENSION_SET`, `xmallocarray`, `runtime_error`, and bounds-check logic from `compile_options`.

## Control flow
The array path validates `along`, computes the destination descriptor shape, allocates or verifies `ret`, and then traverses the source with explicit counters while writing `ncopies` duplicates at the inserted-dimension stride. The scalar path validates a rank-1 result and performs a simple repeated assignment loop.

## Dependencies
Depends on `libgfortran.h` and `<string.h>`, and is built only when `HAVE_GFC_REAL_17` is defined. This makes it one of the more target-specific generated spread files.

## Integration points
This file is one precision-specific member of libgfortran’s `SPREAD` family and is selected for lowered real(kind=17) intrinsic calls. It shares its descriptor and error-handling contracts with the other generated specializations.

## Risks
Support for this kind may be sparse across targets, which can reduce real-world build and test coverage. The explicit multidimensional counter logic remains the main implementation risk if descriptor metadata is inconsistent.

## Test/build signals
The file matches the template structure used across the spread family, which suggests centralized generation. There are no embedded tests, so practical signals are guarded builds and regression tests that reach real(kind=17) spread cases.
