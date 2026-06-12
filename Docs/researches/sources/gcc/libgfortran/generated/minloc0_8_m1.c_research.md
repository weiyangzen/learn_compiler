# Research: sources/gcc/libgfortran/generated/minloc0_8_m1.c

## Purpose
- This generated specialization implements full-array `MINLOC` for `UNSIGNED(1)` arrays with `INTEGER(8)` coordinate results.
- It exports `minloc0_8_m1`, `mminloc0_8_m1`, and `sminloc0_8_m1`.

## Important APIs/Data Structures
- `gfc_array_m1 *array` describes `GFC_UINTEGER_1` source data.
- `gfc_array_i8 *retarray` stores one-based coordinates as `GFC_INTEGER_8`.
- The multidimensional walker uses `count[]`, `extent[]`, `sstride[]`, and `mstride[]`.
- Mask descriptors are normalized to `GFC_LOGICAL_1` byte access before scanning.

## Control Flow
- Rank validation, lazy output allocation, optional bounds checks, and empty-extent zero return are shared across all entry points.
- `minloc0_8_m1` initializes the destination to ones, seeds `minval` from the type-specific high sentinel, and uses `back` to choose tie behavior.
- `mminloc0_8_m1` applies an element-wise mask and preserves zeros when no true mask element is encountered.
- `sminloc0_8_m1` handles scalar-mask cases without building an array mask descriptor.

## Dependencies
- `libgfortran.h` supplies descriptor access, runtime helpers, logical mask conversion, and exported prototypes.
- `<assert.h>` is included but not actively used.
- The file is compiled only with `HAVE_GFC_UINTEGER_1 && HAVE_GFC_INTEGER_8`.

## Integration Points
- Lowered `MINLOC` over `UNSIGNED(1)` arrays with 8-byte result kind uses these runtime helpers.
- The result descriptor contract matches other libgfortran reductions: callers may pass an unallocated output descriptor.
- The file should track behavior with sibling `minloc0_8_m*` and `minloc0_8_i*` units because they are template peers.

## Risks
- The masked numeric `BACK` loop again appears to advance only `base` inside the inner scan, raising the same mask/data synchronization concern.
- Arbitrary-stride traversal relies fully on descriptor correctness and has no internal self-checks.
- Small unsigned kinds can hide sign/ordering assumptions if the shared template is edited carelessly.

## Test/Build Signals
- `export_proto` exposes all three entry points to the rest of the runtime.
- Tests should cover duplicates, masked scans, false scalar masks, empty extents, and non-contiguous sections.
- This specialization only exists on targets with both 1-byte unsigned elements and 8-byte integer result support.
