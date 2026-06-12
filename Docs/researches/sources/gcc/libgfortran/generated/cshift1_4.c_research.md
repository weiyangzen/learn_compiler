# Research: sources/gcc/libgfortran/generated/cshift1_4.c

## Purpose
This generated wrapper is the generic libgfortran entry for `CSHIFT` when the shift array uses `GFC_INTEGER_4` elements. It handles descriptor allocation, `DIM` validation, bounds checking, type dispatch, and a byte-oriented fallback path for storage kinds that are not covered by a typed helper.

## Important APIs/Data Structures
The file defines a private worker `cshift1` and exports `cshift1_4, cshift1_4_char, cshift1_4_char4` so both plain and character-flavored front ends can share the same implementation. It relies heavily on `gfc_array_char`, `array_t`, `index_type`, `GFC_DTYPE_COPY`, `GFC_DIMENSION_SET`, `GFC_DESCRIPTOR_SIZE`, `GFC_DTYPE_TYPE_SIZE`, `bounds_equal_extents`, `bounds_reduced_extents`, `runtime_error`, and `xmallocarray`; the typed helper calls visible in the switch include `cshift1_4_i1, cshift1_4_i2, cshift1_4_i4, cshift1_4_i8, cshift1_4_i16, cshift1_4_r4, cshift1_4_r8, cshift1_4_r10, cshift1_4_r16, cshift1_4_c4, cshift1_4_c8, cshift1_4_c10, cshift1_4_c16`.

## Control Flow
The worker converts `pwhich` into a zero-based dimension, rejects out-of-range `DIM` values, computes the element size and total array size, and allocates or validates the destination descriptor before any data movement. It next checks the reduced-rank `SHIFT` shape, returns early for empty arrays, tries a typed-dispatch fast path based on runtime type-size tags, and otherwise falls back to the same circular-copy algorithm used by the typed kernels but expressed in bytes so it can rotate arbitrary element payloads.

## Dependencies
The wrapper depends on `libgfortran.h` for descriptor semantics and on `<string.h>` for `memcpy` in the contiguous-copy path. Its specialized fast paths also depend on the sibling generated helper objects named in the switch, while the bytewise fallback covers any remaining storage layout that still has a meaningful descriptor size.

## Integration Points
`cshift1_4` is the point where caller-visible `CSHIFT` arguments are converted into runtime descriptor operations: it allocates `ret` on demand, reuses the same worker for `cshift1_4_char` and `cshift1_4_char4`, and funnels only already-validated sections into helper kernels. In the provided subset, this file is the only place where `DIM` range errors and return-shape checks are surfaced for the `GFC_INTEGER_4` shift kind.

## Risks
The dispatch table is an obvious maintenance hotspot because it must stay synchronized with the generated helper set and the runtime type-size tags, while the bytewise fallback is slower and easier to miss in testing than the typed paths. A second risk is that descriptor setup, bounds checks, and copying are mixed in one function, so subtle regressions in zero-stride handling or array allocation can affect every storage kind routed through this entry point.

## Test/Build Signals
The file only builds when `HAVE_GFC_INTEGER_4` is available, and additional cases inside the dispatch table are compiled conditionally for optional 16-byte integers and extended real/complex kinds. There are no self-tests in the source, so useful validation signals are successful compilation of every guarded helper reference and runtime tests that cover `DIM` errors, auto-allocation, character wrappers, typed dispatch, and the generic fallback path.
