# Research: sources/gcc/libgfortran/generated/findloc2_s4.c

## Purpose
Supplies the scalar-result `FINDLOC` implementation for rank-1 `CHARACTER(KIND=4)` arrays. It returns a single 1-based match position, or `0` if no element satisfies the search.

## Important APIs/Data Structures
- `findloc2_s4`, `mfindloc2_s4`, `sfindloc2_s4`.
- `gfc_array_s4` source descriptor and `gfc_array_l1` mask descriptor.
- Length metadata `len_array` and `len_value`.
- `compare_string_char4` and shared descriptor helpers from `libgfortran.h`.

## Control Flow
The unmasked function reads the sole dimension's extent, exits early on empty input, computes a string-scaled stride, and performs a forward or reverse linear scan through the source array. Each step compares the candidate element against `value` using `compare_string_char4`; success returns the current 1-based position and failure after the full scan returns `0`.

The masked variant tracks an additional logical-mask pointer with byte stride and only returns positions that are both masked in and string-equal. The scalar-mask wrapper is intentionally minimal: true delegates to the plain path, false returns `0` immediately.

## Dependencies
Depends on `libgfortran.h`, `HAVE_GFC_UINTEGER_4`, and `compare_string_char4`. Because the result is scalar, it does not need the allocation and descriptor-shaping logic used by `findloc1_*`.

## Integration Points
This file covers the wide-character scalar-result corner of libgfortran's `FINDLOC` family. Front-end lowering can select it for `CHARACTER(KIND=4)` rank-1 searches where the result is a scalar index rather than an index array.

## Risks
Length propagation remains the main correctness dependency. Mask normalization also assumes the logical descriptor's element size is one of the supported widths; otherwise the code faults via `internal_error`. As with the other character variants, comparison policy is delegated to a helper rather than encoded locally.

## Test/Build Signals
Compilation is guarded by `#ifdef HAVE_GFC_UINTEGER_4`. The public `export_proto` declarations and separate masked/scalar-mask symbols are the clearest signs of ABI-level integration.
