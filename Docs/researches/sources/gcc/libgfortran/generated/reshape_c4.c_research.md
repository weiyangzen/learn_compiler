# Research: sources/gcc/libgfortran/generated/reshape_c4.c

## Purpose
Implements the generated libgfortran runtime helper for `RESHAPE` on `COMPLEX(4)` arrays. The routine consumes descriptor-based source, shape, optional pad, and optional order inputs and is compiled only when `HAVE_GFC_COMPLEX_4` is defined.

## Important APIs/Data Structures
The exported function is `reshape_c4`, and the shape/order arguments use `shape_type`, a one-dimensional full descriptor of `index_type`. The implementation keeps separate extent, stride, count, and pointer state for result, source, and pad arrays, and uses packed-size calculations to decide whether it can defer to `reshape_packed`.

## Control Flow
The function determines the target rank from the shape descriptor, coerces nonpositive shape extents to zero, and allocates the return descriptor if needed. It optionally validates target extents, source capacity, and `ORDER` permutation semantics, then either uses the packed bulk helper or falls back to a descriptor-driven copy loop that writes source elements first and repeats pad elements as needed until the destination is full.

## Dependencies
The file depends on `libgfortran.h` for descriptor macros, assertions, allocation, runtime errors, bounds-check configuration, and the declaration of `reshape_packed`. It also assumes the standard libgfortran descriptor representation for all participating arrays.

## Integration Points
This helper is part of the generated `RESHAPE` runtime surface used by compiler lowering for `COMPLEX(4)` arrays. The packed helper integration avoids duplicating contiguous-copy logic, while the fallback iterator works for arbitrary strides and permutations.

## Risks
The fallback iterator is stateful and repetitive, making it vulnerable to generator mistakes or descriptor inconsistencies. Because `COMPLEX(4)` is a lower-precision type, users may also observe more visible rounding artifacts after reshaping with pad reuse, although the code itself only relocates values and does not compute on them.

## Test/Build Signals
Runtime diagnostics cover return-rank mismatch, insufficient source size when no usable pad exists, invalid `ORDER` values or duplicates, and optional extent checks under bounds checking. There is no file-local test harness.
