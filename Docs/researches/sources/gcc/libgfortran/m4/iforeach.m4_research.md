# Research: sources/gcc/libgfortran/m4/iforeach.m4

## Purpose
- Defines reusable m4 templates for whole-array traversal intrinsics that compute one result for an entire array, especially location-style reductions that return index vectors or scalar fallbacks.

## Important APIs/Data Structures
- Macros: `START_FOREACH_FUNCTION`, `START_FOREACH_BLOCK`, `FINISH_FOREACH_FUNCTION`, `START_MASKED_FOREACH_FUNCTION`, `FINISH_MASKED_FOREACH_FUNCTION`, `FOREACH_FUNCTION`, `MASKED_FOREACH_FUNCTION`, `SCALAR_FOREACH_FUNCTION`.
- Uses `index_type`, `GFC_MAX_DIMENSIONS`, descriptor helpers such as `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_STRIDE_BYTES`, and `GFC_DIMENSION_SET`.
- Expects type/name metadata from `iparm.m4`, including `name`, `atype_code`, `rtype_qual`, and the derived descriptor types.

## Control Flow
- Emits an exported unmasked function that validates the return descriptor, extracts per-dimension extents and strides, initializes the destination indices, and walks the source in element order.
- Emits a masked variant that normalizes mask storage to logical-1 when needed, checks extent compatibility, and advances array and mask pointers in lockstep.
- Emits a scalar-mask wrapper that either forwards to the full traversal or returns immediately when the scalar mask is false.

## Dependencies
- Depends on the descriptor ABI exposed by `libgfortran.h`.
- Relies on helper validators such as `bounds_iforeach_return` and `bounds_equal_extents`.
- Is consumed by intrinsic templates such as the `maxloc*` and `minloc*` families.

## Integration Points
- `regenerate.sh` feeds this macro into GNU m4 to produce concrete `generated/*.c` reduction implementations.
- Callers provide the loop body via macro arguments, so this file centralizes traversal semantics shared across many generated intrinsics.

## Risks
- The templates assume filename-derived metadata is correct; a naming mismatch in `iparm.m4` would generate the wrong symbol names and types.
- Mask normalization and manual pointer/stride arithmetic are sensitive to descriptor layout changes and rank-edge cases.
- Early empty-extent exits write zero indices, so behavioral changes here would affect many location intrinsics at once.

## Test/Build Signals
- There are explicit bounds-check hooks and exported prototypes, which indicates these expansions are built into libgfortran’s public intrinsic surface.
- Successful regeneration requires GNU m4 expansion plus a libgfortran build that provides the descriptor helper macros and bounds-check routines.
