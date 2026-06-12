# Research: sources/gcc/libgfortran/intrinsics/cshift0.c

## Purpose
This file implements the generic runtime path for the `CSHIFT` intrinsic, including descriptor setup, specialized dispatch for common scalar types, and a bytewise fallback for arbitrary element representations.

## Important APIs/Data Structures
The core worker is `cshift0(gfc_array_char *ret, const gfc_array_char *array, ptrdiff_t shift, int which, index_type size)`. Macro expansion `DEFINE_CSHIFT(N)` exports typed shift-entry wrappers such as `cshift0_1`, `cshift0_4`, and character-kind variants. The implementation depends heavily on array descriptors, stride/extent arrays, and typed specializations like `cshift0_i4`, `cshift0_r8`, and `cshift0_c8`.

## Control Flow
The function validates the requested dimension, allocates and initializes the result descriptor when needed, and bounds-checks a preallocated result if requested. It first tries fast specialized paths keyed by descriptor type size and alignment; if no exact typed path is safe, it computes byte strides and iterates section by section along the shifted dimension. Contiguous sections use up to two `memcpy` block moves, while noncontiguous sections copy element-by-element and then advance across the remaining dimensions with `count[]`/`extent[]`.

## Dependencies
It depends on `libgfortran.h`, `<string.h>`, compile-time descriptor/type macros, alignment helpers, and the family of generated typed `cshift0_*` helpers linked from elsewhere.

## Integration Points
This is the generic fallback and dispatch layer underneath front-end lowering of `CSHIFT`. It integrates with generated per-type kernels for speed while preserving a fully generic route for odd descriptor layouts and character kinds.

## Risks
The code mixes several dispatch strategies: exact dtype switches, size/alignment heuristics, and a final generic byte loop. That makes it efficient but brittle if descriptor encoding changes, particularly around the documented `REAL(16)`/`_Float128` ambiguity. Incorrect stride arithmetic or dimension normalization would silently corrupt multidimensional results.

## Test/Build Signals
Build signals include successful resolution of all specialized `cshift0_*` symbols and target feature macros for larger kinds. Runtime tests should cover positive and negative shifts, zero-sized arrays, non-unit strides, different `DIM` values, character arrays, and misaligned/generic fallback cases.
