# Research: sources/gcc/libgfortran/m4/ifunction_logical.m4

## Purpose
- Specializes the dimension-reduction template for logical arrays, where source traversal uses byte strides and mask-style logical storage rules rather than generic typed element strides.

## Important APIs/Data Structures
- Defines `START_ARRAY_FUNCTION`, `START_ARRAY_BLOCK`, `FINISH_ARRAY_FUNCTION`, and `ARRAY_FUNCTION`.
- Uses `GFC_DESCRIPTOR_STRIDE_BYTES` for reading logical source arrays and conditionally supports `HAVE_GFC_LOGICAL_16`.
- Tracks per-dimension extents and result strides similarly to `ifunction.m4`, but with logical-specific storage handling.

## Control Flow
- Builds or validates the reduced-rank result descriptor, then iterates each section with byte-based source movement.
- Uses the same count-array traversal pattern as the generic template while leaving the actual reduction body to the caller macro arguments.
- Does not provide a masked-template family in this file; the exposed surface is the unmasked `ARRAY_FUNCTION` path.

## Dependencies
- Depends on `iparm.m4` for filename-derived types and names and on `libgfortran` descriptor helpers for logical arrays.
- Requires runtime support functions such as `runtime_error` and `xmallocarray`.

## Integration Points
- Intended for logical-valued/generated reductions where raw byte strides are required instead of typed pointer arithmetic.
- Feeds GNU m4 regeneration for generated libgfortran intrinsic implementations.

## Risks
- Logical storage size is target-dependent, so the direct byte-stride handling must stay aligned with descriptor semantics.
- Because the template diverges from `ifunction.m4`, logical reductions can drift behaviorally from numeric reductions if only one template is updated.
- Incorrect extent validation here would surface as wrong destination shapes rather than immediate compile failures.

## Test/Build Signals
- Contains explicit runtime extent validation for supplied return arrays, which is a key signal that generated users are expected to be checked in libgfortran test coverage.
- Compilation depends on logical-kind feature macros such as `HAVE_GFC_LOGICAL_16` matching the target configuration.
