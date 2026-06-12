# Research: sources/gcc/libgfortran/generated/all_l4.c

## Purpose
Provides the kind-4 logical result implementation of the Fortran `ALL` intrinsic over an arbitrary-kind logical source array.

## Important APIs/Data Structures
- Entry point `all_l4`.
- `gfc_array_l4` destination descriptor with rank/extent/stride metadata.
- Runtime helpers `xmallocarray`, `runtime_error`, `internal_error`, and macro `GFOR_POINTER_TO_L1`.

## Control Flow
After translating `DIM` to zero-based indexing, the function derives the output rank and extent list by omitting the reduced dimension. It allocates the result buffer if absent, or validates a caller-supplied one. The source pointer is then normalized to a logical-kind-1 walkable view, and the function iterates each result section. Within each section it breaks on the first false source element; otherwise it emits true, including the defined empty-reduction case.

## Dependencies
- Compiles only with `HAVE_GFC_LOGICAL_4`.
- Relies on libgfortran’s descriptor ABI and compile-time bounds-check option.

## Integration Points
- Called by generated runtime stubs for `ALL` returning kind-4 logicals.
- Works with source logical arrays across the supported runtime kinds selected at configure time.

## Risks
- Rank-reduced output descriptors are built manually, so off-by-one mistakes would corrupt bounds or traversal.
- The manual carry loop is a common hot spot for subtle multidimensional bugs.

## Test/Build Signals
- Feature presence is visible through `HAVE_GFC_LOGICAL_4`.
- Bounds-check failures point directly to incorrect caller result descriptors.
- Cross-kind regression tests should show the same truth values as other `ALL` implementations.
