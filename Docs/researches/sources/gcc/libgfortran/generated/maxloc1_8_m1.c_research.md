# Research: sources/gcc/libgfortran/generated/maxloc1_8_m1.c

## Purpose
This generated specialization implements `MAXLOC` over `gfc_array_m1` data using `GFC_UINTEGER_1` elements and `INTEGER(8)` result indices. It provides the standard unmasked reducer plus array-mask and scalar-mask entry points.

## Important APIs/Data Structures
- Exported entry points: `maxloc1_8_m1`, `mmaxloc1_8_m1`, `smaxloc1_8_m1`.
- Descriptors: `gfc_array_m1` source, `gfc_array_i8` destination, `gfc_array_l1` array mask.
- Descriptor helpers: `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_STRIDE_BYTES`, `GFC_DIMENSION_SET`, `GFC_DESCRIPTOR_SIZE`.
- Runtime services: `xmallocarray`, `runtime_error`, `bounds_ifunction_return`, `bounds_equal_extents`, `GFOR_POINTER_TO_L1`.
- Slice-local state: `GFC_UINTEGER_1 maxval`, `GFC_INTEGER_8 result`, and the shared per-dimension stride/extent arrays.

## Control Flow
- `maxloc1_8_m1` validates the reduction dimension, computes the reduced result shape, allocates or validates the destination descriptor, and iterates over each slice.
- The unmasked scan compares unsigned 1-byte values. In the non-infinity case it seeds `maxval` with `0`, so the initial `result = 1` already corresponds to the first possible maximum in all-zero slices.
- `mmaxloc1_8_m1` handles null masks by delegation, otherwise converts the mask to logical-1 storage, enforces extent compatibility under bounds checking, and only visits true mask entries.
- `smaxloc1_8_m1` short-circuits false scalar masks by producing zero-filled results and avoids touching source data in that path.

## Dependencies
- Includes `libgfortran.h` and `<assert.h>`.
- Built only when `HAVE_GFC_UINTEGER_1` and `HAVE_GFC_INTEGER_8` are available.
- Depends on libgfortran descriptor metadata, allocation, logical mask conversion, and runtime diagnostics.

## Integration Points
- Used by front-end lowered `MAXLOC` calls on `m1`-kind unsigned storage with 8-byte result indices.
- Shares the same reduced-rank descriptor contract and 1-based result convention as the other MAXLOC runtime helpers.
- The masked helpers encode Fortran `MASK=` behavior without requiring the caller to branch manually.

## Risks
- The unsigned specialization relies on a zero sentinel instead of “first element” seeding, so understanding the initial `result = 1` is important when auditing tie behavior.
- Pointer arithmetic over strides remains the primary correctness dependency; bad descriptors can still misaddress memory after the explicit shape checks.
- The file is generated, so direct edits are easy to lose if the generator is rerun.

## Test/Build Signals
- ABI visibility is declared with `export_proto(...)`.
- Compile-time guards ensure the variant only exists on targets with the required unsigned and 8-byte integer support.
- Runtime error paths cover bad `DIM`, wrong result rank/extents, funny logical mask sizes, and mask/source extent mismatches when bounds checking is active.
