# Research: sources/gcc/libgfortran/generated/eoshift3_16.c

## Purpose
This generated libgfortran file implements the `EOSHIFT` intrinsic for descriptors whose `SHIFT` argument is stored as `GFC_INTEGER_16`. It shifts each section of a character-storage array along one dimension and fills vacated elements from an optional `BOUND` array or from a caller-selected filler pattern.

## Important APIs/Data Structures
- Static worker `eoshift3(...)` operates on `gfc_array_char` result/source descriptors plus a `gfc_array_i16` shift descriptor.
- Exported entry points are `eoshift3_16`, `eoshift3_16_char`, and `eoshift3_16_char4`.
- Descriptor helpers drive all metadata access: `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_STRIDE_BYTES`, `GFC_DESCRIPTOR_SIZE`, `GFC_DIMENSION_SET`, and `GFC_DTYPE_COPY`.
- Runtime helpers include `size0`, `xmallocarray`, `bounds_equal_extents`, `bounds_reduced_extents`, and `compile_options.bounds_check`.

## Control Flow
- Resolve the shifted dimension from `pwhich`, defaulting to dimension 0 when `pwhich == NULL`.
- Allocate `ret` when needed, copy descriptor type metadata from `array`, and compute per-dimension byte strides for the result, source, shift array, and optional bound array.
- For each slice orthogonal to the shifted dimension, clamp the requested shift magnitude to the slice length, move the preserved region with `memcpy` or elementwise copies, then fill the vacated region from `BOUND` or the supplied filler bytes.
- Advance a manual multidimensional counter over the non-shift dimensions until every section has been processed.

## Dependencies
- Includes `libgfortran.h` for descriptor definitions, bounds helpers, allocation, and export macros.
- Includes `<string.h>` for `memcpy` and `memset`.
- Compiles only under `#if defined (HAVE_GFC_INTEGER_16)`.

## Integration Points
- Called by compiler-lowered `EOSHIFT` expressions whose shift array kind is 16-byte integer.
- `eoshift3_16` uses a zero-byte filler, while `eoshift3_16_char` and `eoshift3_16_char4` switch the fallback filler to a blank character for character intrinsic semantics.
- Relies on descriptor metadata prepared by the front end and on libgfortran bounds checking when enabled.

## Risks
- The initialization path assigns `ret->base_addr = xmallocarray(...)` twice; the first allocation is overwritten immediately, which looks like a small leak unless the generator intentionally tolerates it.
- When `bound == NULL`, `bptr` is initialized to `NULL` but still participates in pointer arithmetic while iterating slices. The code never dereferences it in that case, but the arithmetic is non-obvious and could be undefined-behavior sensitive.
- Very large extents and stride products can amplify copy sizes and offset calculations; correctness depends on descriptor metadata already being valid.

## Test/Build Signals
- Symbol export is explicit through `export_proto(...)`.
- The file is generated, heavily descriptor-driven, and has no local self-test hooks.
- Confidence comes from libgfortran intrinsic coverage and from successful builds on targets that define `HAVE_GFC_INTEGER_16`.
