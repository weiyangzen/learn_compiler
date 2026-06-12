# Research: sources/gcc/libgfortran/generated/count_1_l.c

## Purpose
Implements `COUNT` with kind-1 integer output, counting true logical elements along one selected dimension.

## Important APIs/Data Structures
- Exported function `count_1_l`.
- `gfc_array_i1` result descriptor and generic logical source descriptor.
- Descriptor helpers, `xmallocarray`, `runtime_error`, and `GFOR_POINTER_TO_L1`.

## Control Flow
The function computes the rank-reduced output shape, allocates or validates the result descriptor, and constructs stride arrays for the non-reduced dimensions. It converts the logical source base pointer to a kind-1 view and iterates each destination section. For each section it accumulates the number of true elements across the reduced axis into a `GFC_INTEGER_1` result; if the axis length is zero, it writes zero.

## Dependencies
- Guarded by `HAVE_GFC_INTEGER_1`.
- Uses the common descriptor ABI and runtime state from libgfortran.

## Integration Points
- Provides runtime support for `COUNT` when the result kind is integer*1.
- Shares the same logical source normalization path as `ALL` and `ANY`.

## Risks
- A kind-1 result can overflow for large slices, which is inherent to the requested result kind rather than checked here.
- Traversal depends on correct descriptor metadata and can silently misbehave without bounds checking.

## Test/Build Signals
- Compilation requires kind-1 integer support.
- Runtime bounds checks catch shape mismatches in caller-supplied return arrays.
- Tests should include overflow-adjacent cases, empty slices, and mixed logical source kinds.
