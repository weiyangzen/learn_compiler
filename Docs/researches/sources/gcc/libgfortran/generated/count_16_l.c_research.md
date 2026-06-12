# Research: sources/gcc/libgfortran/generated/count_16_l.c

## Purpose
Implements the `COUNT` intrinsic with kind-16 integer results by reducing one dimension of a logical array and returning per-slice true-element counts.

## Important APIs/Data Structures
- Exported entry point `count_16_l`.
- `gfc_array_i16` result descriptor and generic logical source descriptor `gfc_array_l1`.
- Descriptor macros, `xmallocarray`, `runtime_error`, `internal_error`, `GFOR_POINTER_TO_L1`.

## Control Flow
The routine converts `DIM` to zero-based indexing, derives the output rank and extents, and allocates or validates the destination descriptor. It normalizes the source pointer to a kind-1 logical walk and initializes counters for each non-reduced dimension. The outer traversal visits each result cell, while the inner loop walks the reduced axis and increments a `GFC_INTEGER_16` accumulator for each true source element. Empty reductions write zero.

## Dependencies
- Compiled only with `HAVE_GFC_INTEGER_16`.
- Accepts source logical arrays of the supported runtime widths.

## Integration Points
- Supports `COUNT(..., DIM=...)` when the language-side result kind is integer*16.
- Depends on descriptor kind support established during configuration.

## Risks
- Very large slice counts rely on the wider integer result kind here, but wrong descriptor shapes can still corrupt traversal.
- Unsupported logical source widths trigger `internal_error`.

## Test/Build Signals
- Presence of `HAVE_GFC_INTEGER_16` controls compilation.
- Bounds-check mode provides runtime signals for incorrect preallocated result shapes.
- Tests should verify empty-slice zero counts and exact agreement with scalar counting.
