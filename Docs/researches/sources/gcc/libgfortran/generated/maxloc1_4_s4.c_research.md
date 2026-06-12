# Research: sources/gcc/libgfortran/generated/maxloc1_4_s4.c

## Purpose
This file is the `s4` character-storage specialization of libgfortran’s generated `MAXLOC` runtime, returning `INTEGER(4)` indices. It implements unmasked, array-masked, and scalar-masked reductions for fixed-length character values stored as `GFC_UINTEGER_4` code units.

## Important APIs/Data Structures
- Exported entry points: `maxloc1_4_s4`, `mmaxloc1_4_s4`, `smaxloc1_4_s4`.
- Comparison helper: `compare_fcn(const GFC_UINTEGER_4 *, const GFC_UINTEGER_4 *, gfc_charlen_type)`, using `memcmp_char4` in the normal `sizeof(GFC_UINTEGER_4) != 1` case.
- Array descriptors: `gfc_array_s4` for the source, `gfc_array_i4` for the result, `gfc_array_l1` for array masks.
- Character-specific state: `string_len`, plus source strides scaled by `string_len`.
- Runtime helpers and metadata macros: `GFC_DESCRIPTOR_*`, `GFC_DIMENSION_SET`, `xmallocarray`, `runtime_error`, `bounds_ifunction_return`, `bounds_equal_extents`, `GFOR_POINTER_TO_L1`.

## Control Flow
- `maxloc1_4_s4` reduces along `DIM` by iterating all remaining dimensions, allocating or validating the result descriptor for the input rank minus one.
- Each slice performs lexicographic comparison of fixed-width string records. The first visited element seeds `maxval`; later ties use `>=` when `back` is true and `>` otherwise.
- `mmaxloc1_4_s4` adds mask descriptor handling, shape checks, and a first-true-mask seeding pass so masked reductions only compare participating elements.
- `smaxloc1_4_s4` either forwards to the plain reducer (`mask == NULL || *mask`) or constructs the reduced-shape result and fills zeros when the scalar mask is false.

## Dependencies
- Includes `libgfortran.h`, `<string.h>`, and `<assert.h>`.
- Guarded by `HAVE_GFC_UINTEGER_4` and `HAVE_GFC_INTEGER_4`.
- Depends on libgfortran’s descriptor ABI, character comparison helpers, allocation, and runtime diagnostics.

## Integration Points
- Serves compiler-lowered `MAXLOC` on `s4` character arrays with `INTEGER(4)` results.
- Works with caller-supplied `string_len` to interpret multi-code-unit records.
- The three entry points line up with unmasked, array-mask, and scalar-mask Fortran intrinsic forms.

## Risks
- Raw lexical comparison over storage units means behavior is defined by code-unit ordering, not collation rules.
- Incorrect descriptor stride or `string_len` values would misaddress records because all movement is pointer arithmetic over storage units.
- This is generated template code, so maintenance changes should be made in the generator rather than only in this file.

## Test/Build Signals
- `export_proto(...)` exposes the runtime ABI symbols.
- Runtime checks cover invalid `DIM`, wrong return rank/extents, and mismatched array-mask extents when bounds checking is active.
- No standalone tests live in this source; build confidence comes from the compile-time feature guards and the repeated validated runtime pattern.
