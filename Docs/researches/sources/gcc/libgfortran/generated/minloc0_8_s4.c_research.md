# Research: sources/gcc/libgfortran/generated/minloc0_8_s4.c

## Purpose
This file is the CHARACTER(kind=4) sibling of the whole-array `MINLOC` runtime reducer, returning an `INTEGER(8)` location vector for the lexicographically smallest element in the input array. It exports `minloc0_8_s4`, `mminloc0_8_s4`, and `sminloc0_8_s4`.

## Important APIs/data structures
- `gfc_array_s4`, `gfc_array_i8`, and `gfc_array_l1` descriptors encode the source CHARACTER(4) array, the result vector, and optional mask array.
- `compare_fcn` compares string payloads over `len` logical characters and routes to `memcmp_char4` when element width exceeds one byte.
- Descriptor helpers `GFC_DESCRIPTOR_*` and `GFC_DIMENSION_SET` supply rank, extents, strides, and return-shape setup.
- `xmallocarray`, `bounds_iforeach_return`, and `bounds_equal_extents` cover allocation and bounds-checked shape validation.

## Control flow
- `minloc0_8_s4` validates the source rank, allocates a rank-length result vector when needed, computes source strides as `descriptor_stride * len`, and returns zeros immediately if any dimension is empty.
- It seeds the destination with ones, then iterates through all array elements using nested-loop emulation based on `count[]` and per-dimension stride rewinds.
- The minimum tracker is pointer-based (`const GFC_UINTEGER_4 *minval`); each candidate string replaces the current best on first sight or on lexicographically smaller comparison, with `back` enabling last-match tie selection.
- `mminloc0_8_s4` adds array-mask traversal using normalized `LOGICAL(1)` mask storage and writes zeros when no masked element qualifies.
- `sminloc0_8_s4` handles scalar logical masks by delegating on true/missing masks or returning a correctly shaped zero vector on false masks.

## Dependencies
- `libgfortran.h` for array descriptors, runtime error paths, mask conversion helpers, and prototype export macros.
- `<string.h>` for bytewise comparison support.
- `<stdlib.h>`, `<assert.h>`, and `<limits.h>` are part of the generated support include set.

## Integration points
- Serves libgfortran callers lowering whole-array `MINLOC` over CHARACTER(kind=4) inputs.
- Integrates with the common descriptor ABI and the shared character comparison helper `memcmp_char4`.
- Exists only when the target defines both `HAVE_GFC_UINTEGER_4` and `HAVE_GFC_INTEGER_8`.

## Risks
- Character stride scaling by `len` is easy to get wrong in generator code; any mismatch would corrupt traversal across non-contiguous arrays.
- The result depends on low-level comparison helpers rather than locale-aware ordering, so semantics are storage-order lexicographic.
- Bounds checks are conditional; without them, incompatible preallocated result descriptors can misbehave.
- As generated code, divergence from other `minloc0_*` instantiations is unlikely intentional and should be treated as a template issue.

## Test/build signals
- Compile guard coverage indicates target-specific emission.
- Runtime signals to validate include empty dimensions, all-false masks, scalar false mask short-circuiting, and `back` behavior on equal CHARACTER(4) values.
- The presence of both array-mask and scalar-mask wrappers shows the file participates in the full Fortran `MINLOC` calling surface.
