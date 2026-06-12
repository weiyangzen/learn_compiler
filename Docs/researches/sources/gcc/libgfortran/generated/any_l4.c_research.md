# Research: sources/gcc/libgfortran/generated/any_l4.c

## Purpose
Supplies the kind-4 logical result implementation for the Fortran `ANY` intrinsic.

## Important APIs/Data Structures
- Entry point `any_l4`.
- `gfc_array_l4` for the destination, `gfc_array_l1` as the generic logical input ABI.
- Descriptor accessors, `xmallocarray`, and runtime error support.

## Control Flow
The routine translates `DIM` to zero-based form, computes the rank-reduced destination shape, allocates or validates the result buffer, and records stride metadata for the outer traversal. It converts the source pointer to a kind-1 logical walk and iterates sections with a manual carry loop. Each section returns true immediately on the first set logical; otherwise the stored answer is false, including for empty reductions.

## Dependencies
- Compiled under `HAVE_GFC_LOGICAL_4`.
- Shares libgfortran descriptor semantics and bounds-check behavior with sibling reductions.

## Integration Points
- Exported through `export_proto(any_l4)` for runtime use by compiled Fortran code.
- Interacts with descriptor size tags established by the configured runtime kinds.

## Risks
- The multidimensional traversal is hand-written and duplicated across variants, so fixes must remain synchronized.
- Source kind normalization assumes only supported logical widths appear at runtime.

## Test/Build Signals
- Compile-time presence is controlled by logical kind-4 support.
- Bounds-checking executions reveal shape mismatches in caller-supplied results.
- Regression tests should cover short-circuit positives and all-false slices.
