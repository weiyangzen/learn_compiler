# Research: sources/gcc/libgfortran/generated/minloc0_4_s4.c

## Purpose
- This generated specialization implements full-array `MINLOC` for `CHARACTER(KIND=4)` arrays and returns one-based coordinates as `INTEGER(4)`.
- The exported entry points are `minloc0_4_s4`, `mminloc0_4_s4`, and `sminloc0_4_s4`, each taking a character length argument.

## Important APIs/Data Structures
- `gfc_array_s4 *array` describes fixed-length character elements stored as `GFC_UINTEGER_4`.
- `gfc_array_i4 *retarray` is a rank-1 vector of `GFC_INTEGER_4` coordinates.
- `compare_fcn` centralizes lexical comparison and dispatches to `memcmp_char4` for 4-byte character units.
- `sstride[]` is multiplied by `len`, while `mstride[]` uses `GFC_DESCRIPTOR_STRIDE_BYTES(mask,n)` because mask traversal is byte-oriented.

## Control Flow
- The routines share the standard rank validation, lazy output allocation, bounds checks, and empty-extent zero return.
- `minloc0_4_s4` compares character elements lexicographically by pointer plus `len`, updating the winning pointer and coordinates when a smaller string is seen. `back` makes ties prefer later coordinates.
- `mminloc0_4_s4` applies the same lexical comparison only when the normalized logical mask entry is true.
- `sminloc0_4_s4` is the scalar-mask adapter around the unmasked scan.

## Dependencies
- `libgfortran.h` supplies the descriptor ABI, runtime support, logical-mask helpers, and the `memcmp_char4` helper used by `compare_fcn`.
- `<stdlib.h>`, `<string.h>`, `<assert.h>`, and `<limits.h>` are imported by the character generator template.
- Build emission requires `HAVE_GFC_UINTEGER_4 && HAVE_GFC_INTEGER_4`.

## Integration Points
- These routines are the runtime implementation for compiler-lowered `MINLOC` over `CHARACTER(KIND=4)` arrays with default integer locations.
- The explicit `len` argument ties this specialization into libgfortran’s fixed-length character calling convention.
- It is the wide-character sibling of `minloc0_4_s1.c`, so most behavior should be checked in tandem.

## Risks
- The code stores the current minimum as a pointer into the original array, so any unexpected aliasing or mutation during the call would invalidate comparisons.
- The distinction between unit-sized `memcmp` and `memcmp_char4` is subtle; mistakes in generator selection would produce wrong lexical ordering.
- Character stride scaling by `len` is a specialized rule that is easy to break if the shared template is refactored carelessly.

## Test/Build Signals
- `export_proto` marks all three symbols as part of the runtime ABI.
- Coverage should include varying lengths, wide-character ordering, masks, `BACK` tie handling, and strided descriptors.
- The use of `memcmp_char4` is the strongest file-local signal that this path is for 4-byte character storage.
