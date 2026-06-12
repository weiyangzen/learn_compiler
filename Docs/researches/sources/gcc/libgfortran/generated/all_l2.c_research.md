# Research: sources/gcc/libgfortran/generated/all_l2.c

## Purpose
Implements `ALL` with a kind-2 logical destination, reducing one axis of a logical array into a rank-reduced logical result.

## Important APIs/Data Structures
- Exported function `all_l2`.
- `gfc_array_l2` result descriptor and generic logical source descriptor `gfc_array_l1`.
- Descriptor access macros, allocator `xmallocarray`, and runtime diagnostics.

## Control Flow
The function computes the result shape from the source descriptor minus the selected dimension, allocates or validates the destination descriptor, and builds source/destination stride tables. It converts the source base pointer to a kind-1 logical view regardless of original logical width. The main loop visits each destination element, checks all elements along the reduced axis, and writes true only if every source element is set; empty reductions are treated as true.

## Dependencies
- Guarded by `HAVE_GFC_LOGICAL_2`.
- Uses shared libgfortran descriptor conventions and bounds-check state.

## Integration Points
- Serves runtime lowering for `ALL` when the generated Fortran code expects kind-2 logical results.
- Shares source-kind acceptance with the other `ALL` variants, so configure-time logical-kind support affects reachable inputs.

## Risks
- Result correctness depends on correct manual loop carry logic across multidimensional sections.
- Unexpected logical source sizes terminate through `internal_error`, so ABI drift would be fatal.

## Test/Build Signals
- Successful compilation indicates kind-2 logical support exists.
- Runtime extent validation provides a strong signal for mismatched caller descriptors.
- Tests should confirm empty-slice true semantics and identical logical answers versus `all_l1`.
