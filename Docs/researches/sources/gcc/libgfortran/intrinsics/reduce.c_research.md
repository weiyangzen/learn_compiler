# Research: sources/gcc/libgfortran/intrinsics/reduce.c

## Purpose
Implements the generic runtime for the Fortran `REDUCE` intrinsic. It reduces an array along a selected dimension or to a scalar by repeatedly invoking a frontend-generated wrapper for the user-supplied reduction operation.

## Important APIs and Data Structures
- `parray`: a full array descriptor alias used to treat arbitrary element types uniformly.
- `reduce(...)`: core implementation for array and scalar reductions.
- `reduce_scalar(...)`: convenience wrapper that builds a rank-0 descriptor and returns allocated storage.
- `reduce_c(...)` and `reduce_scalar_c(...)`: character-specialized entry points that reuse the generic implementation.
- Descriptor macros such as `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, and `GFC_DESCRIPTOR_SIZE` drive all shape and address calculations.

## Control Flow
The function validates `DIM` against the source rank, decides whether the result is scalar, and reshapes the source logically into three factors: dimensions before the reduction axis, the reduction axis itself, and dimensions after it. It allocates result storage plus a temporary reduction buffer and zeroed scratch element. For each logical output position it finds the first participating element, then folds subsequent elements through the `operation` callback, skipping masked-out elements when `MASK` is present. Completed reductions are copied into the result via the same callback interface; empty reductions either use `IDENTITY` or raise a runtime error.

## Dependencies
- `libgfortran.h` for descriptor macros, runtime allocation, and `runtime_error`.
- `string.h` for `memcpy` in the scalar character wrapper.
- Frontend-generated wrappers for `operation`, which encode assignment and optional-argument behavior.

## Integration Points
This file is tightly coupled to GCC Fortran frontend lowering: the comments describe that the frontend rewrites the scalar reduction operator into a three-pointer subroutine so the runtime can remain type-agnostic. Character entry points rely on frontend-enforced length compatibility, and `reduce_scalar_c` assumes the frontend marks the scalar symbol allocatable when needed.

## Risks
- The implementation uses manual descriptor arithmetic; stride or rank mismatches would corrupt memory rather than fail softly.
- `ordered` is accepted but unused, so any semantic dependence must be handled elsewhere.
- `reduce_scalar_c` assigns `res = ret.base_addr` when `res == NULL`, but that only updates the local parameter and does not return the allocation to the caller.
- Shape checking against `MASK` is guarded by `masked`, but `masked` is initialized false and never set true, so the intended shape validation path is effectively disabled.

## Test/Build Signals
The file exports generic and character entry points with `export_proto`/`iexport_proto`, indicating ABI-facing runtime hooks. Useful validation signals are rank/dimension mismatch handling, masked empty reductions with and without `IDENTITY`, scalar vs. array results, and character reductions where element sizes come from the descriptor rather than C types.
