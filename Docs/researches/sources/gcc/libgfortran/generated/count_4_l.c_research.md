# Research: sources/gcc/libgfortran/generated/count_4_l.c

## Purpose
Implements the `COUNT` intrinsic returning kind-4 integers for each slice reduced along the chosen dimension.

## Important APIs/Data Structures
- Exported function `count_4_l`.
- `gfc_array_i4` result descriptor and generic logical source descriptor.
- Descriptor helpers, `xmallocarray`, `runtime_error`, `internal_error`, and source logical normalization helper.

## Control Flow
The function derives the result rank and extents, allocates or validates the result descriptor, and records source/destination stride tables for the manual multidimensional walk. It converts the source base pointer to a kind-1 logical view and then iterates every destination section. The inner loop counts true logical values along the reduced axis into a kind-4 accumulator; zero-length reductions store zero.

## Dependencies
- Compiled only with `HAVE_GFC_INTEGER_4`.
- Relies on the shared libgfortran array descriptor contract.

## Integration Points
- Selected for `COUNT` results of integer kind 4.
- Shares the same source-kind acceptance and descriptor semantics as the other reduction kernels.

## Risks
- Bounds mismatch detection is optional at runtime, so unchecked callers can still mis-shape outputs.
- Manual carry logic must stay aligned with sibling files to avoid variant-specific bugs.

## Test/Build Signals
- `HAVE_GFC_INTEGER_4` controls presence in the build.
- Bounds-check errors provide a direct signal for invalid result descriptors.
- Tests should verify counts on dense true inputs, sparse inputs, and empty slices.
