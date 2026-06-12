# Research: sources/gcc/libgfortran/generated/reshape_r8.c

## Purpose
Implements the `RESHAPE` intrinsic specialization for `GFC_REAL_8` arrays. It builds or validates a destination descriptor and repacks source values into the requested result shape, using `PAD` as needed.

## Important APIs/data structures
The file exports `reshape_r8`, with `gfc_array_r8` descriptors for result, source, and pad arrays. `shape` and `order` use the local `shape_type`, and the implementation relies on descriptor macros, `GFC_DIMENSION_SET`, `xmallocarray`, `runtime_error`, `GFC_ASSERT`, `reshape_packed`, and the bounds-check option state.

## Control flow
The routine reads shape metadata, normalizes nonpositive extents to zero, allocates the result descriptor on demand, and stops immediately for an empty requested shape. Under bounds checking it validates destination extents, total source size, and permutation correctness, then chooses either a contiguous `reshape_packed` transfer or a manual counter-driven traversal across source and pad storage.

## Dependencies
Depends on `libgfortran.h` and is compiled only when `HAVE_GFC_REAL_8` is defined. There are no additional includes or file-local helper functions beyond the generated specialization.

## Integration points
This is the common double-precision real reshape entry point used by lowered Fortran intrinsic calls. It is tightly integrated with the libgfortran descriptor ABI and the shared packed reshape helper.

## Risks
The slow path contains complex state transitions when the source is exhausted and padding begins, so descriptor mistakes can become hard-to-debug memory-walk errors. Bounds checks catch some user-facing misuse, but only when the corresponding runtime option is enabled.

## Test/build signals
The structure mirrors the rest of the generated reshape family and therefore inherits their template consistency. There are no in-file tests, so coverage has to come from libgfortran regression tests for double-precision `RESHAPE`, especially with `ORDER` and noncontiguous operands.
