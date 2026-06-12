# Research: sources/gcc/libgfortran/generated/spread_c16.c

## Purpose
Implements the `SPREAD` intrinsic specialization for `GFC_COMPLEX_16` inputs. It creates a result descriptor with one extra dimension and replicates each complex(kind=16) source value across that new dimension.

## Important APIs/data structures
Defines `spread_c16` for array inputs and `spread_scalar_c16` for scalar inputs, all centered on `gfc_array_c16` descriptors. The implementation uses descriptor rank/extent/stride helpers, `GFC_DIMENSION_SET`, `xmallocarray`, `runtime_error`, and optional bounds checking from `compile_options.bounds_check`.

## Control flow
The array path validates that the destination rank is source rank plus one, checks that `along` is within that rank, and either initializes a fresh result descriptor or validates an existing one. It then walks the source descriptor with explicit per-dimension counters and writes `ncopies` replicated values at offsets separated by the inserted-dimension stride; the scalar path reduces the work to a simple one-dimensional fill loop.

## Dependencies
Depends on `libgfortran.h`, includes `<string.h>`, and is built only when `HAVE_GFC_COMPLEX_16` is defined. No additional local helpers are introduced.

## Integration points
This file is the complex(kind=16) specialization in libgfortran’s generated `SPREAD` family and serves lowered intrinsic calls for this element kind. It shares descriptor semantics with the other spread implementations.

## Risks
The code path for preallocated destinations relies on accurate extents and strides supplied by the caller. Noncontiguous arrays and inserted-dimension stride handling are the main complexity hotspots if descriptor metadata is wrong.

## Test/build signals
The implementation is template-generated and closely aligned with sibling files. No file-local tests exist, so meaningful signals are successful guarded compilation and runtime regression coverage for complex(kind=16) spread operations, including scalar-source cases.
