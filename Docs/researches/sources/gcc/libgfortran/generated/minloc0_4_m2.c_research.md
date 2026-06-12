# Research: sources/gcc/libgfortran/generated/minloc0_4_m2.c

## Purpose
- This file implements generated full-array `MINLOC` support for `UNSIGNED(2)` arrays, returning one-based coordinates as `INTEGER(4)`.
- The exported ABI is split into `minloc0_4_m2`, `mminloc0_4_m2`, and `sminloc0_4_m2`.

## Important APIs/Data Structures
- `gfc_array_m2 *array` wraps `GFC_UINTEGER_2` storage through libgfortran descriptors.
- `gfc_array_i4 *retarray` is reshaped to a rank-1 location vector with one slot per source dimension.
- `count[]`, `extent[]`, `sstride[]`, and `mstride[]` are the generator’s state arrays for multidimensional traversal and mask synchronization.
- Logical masks are normalized through `GFOR_POINTER_TO_L1` after examining `GFC_DESCRIPTOR_SIZE(mask)`.

## Control Flow
- The code validates rank, allocates the result descriptor when needed, and performs optional bounds checks for result/source and mask/source pairs.
- If any source extent is zero or negative, the routines immediately write zeros and return.
- `minloc0_4_m2` initializes `minval` to an extreme high unsigned value and walks the descriptor manually; `back` switches comparisons from `<` to `<=`.
- `mminloc0_4_m2` treats false mask elements as skipped inputs and starts from an all-zero destination to represent “no selected element yet.”
- `sminloc0_4_m2` reduces scalar-mask handling to either delegation or an all-zero result.

## Dependencies
- `libgfortran.h` is the real dependency surface for descriptors, runtime errors, allocation, logical masks, and exported prototypes.
- `<assert.h>` is included but not referenced directly.
- Compilation requires both `HAVE_GFC_UINTEGER_2` and `HAVE_GFC_INTEGER_4`.

## Integration Points
- The front end can target these helpers when lowering `MINLOC` over `UNSIGNED(2)` arrays to default integer results.
- Result allocation and descriptor reuse follow libgfortran’s standard reduction ABI, so callers do not manage the output buffer manually.
- The file’s semantics are intentionally aligned with sibling `minloc0_*` specializations generated from the same template.

## Risks
- The numeric masked `back` path appears to advance the data pointer without advancing the mask pointer inside the same inner loop, which deserves scrutiny as a likely correctness risk.
- Manual carry logic that resets `count[n]` and rewinds pointers at dimension boundaries is compact but fragile under generator mistakes.
- Because this is generated code, readers can easily miss behavior that is inherited from the template rather than obvious in one specialization.

## Test/Build Signals
- `export_proto` makes the three symbols visible as runtime entry points.
- Relevant tests should cover rank>1 arrays, masked and scalar-masked forms, `BACK` tie behavior, and sliced descriptors with non-unit strides.
- The specialization only builds on targets that expose the required kind macros, so coverage can vary significantly by platform.
