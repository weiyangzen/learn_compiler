# Research: sources/gcc/libgfortran/generated/minloc0_16_s1.c

## Purpose
This file implements whole-array `MINLOC` for character kind-1 arrays, returning `INTEGER(16)` coordinates. It exports `minloc0_16_s1`, `mminloc0_16_s1`, and `sminloc0_16_s1` and differs from numeric variants by comparing fixed-length character elements lexicographically.

## Important APIs/Data Structures
- `gfc_array_s1` is the source descriptor and `gfc_array_i16` is the result descriptor.
- `gfc_charlen_type len` is passed explicitly and is folded into every source stride as `stride * len`.
- `compare_fcn` dispatches to `memcmp` for one-byte storage or `memcmp_char4` for multi-byte character units.
- `back`, `count[]`, `extent[]`, `sstride[]`, `mstride[]`, and `dstride` control tie-breaking and traversal.

## Control Flow
`minloc0_16_s1` validates rank, allocates or checks the result vector, returns zeros for empty extents, then scans the full array while keeping `minval` as a pointer to the current winning element. Each comparison is `compare_fcn(base, minval, len)`, with `<=` used when `back` is true and `<` otherwise. `mminloc0_16_s1` adds logical-mask normalization, mask extent checks, zero-initialized outputs, and masked selection semantics. `sminloc0_16_s1` delegates to the unmasked path when the scalar mask is true and otherwise returns a zero vector. The file explicitly defines `HAVE_BACK_ARG`, so the generated wrappers always preserve the `back` argument.

## Dependencies
Dependencies include `libgfortran.h`, `stdlib.h`, `string.h`, `limits.h`, `assert.h`, `xmallocarray`, `runtime_error`, `bounds_iforeach_return`, `bounds_equal_extents`, `compile_options.bounds_check`, `memcmp_char4`, and `GFOR_POINTER_TO_L1`. Build gating is `HAVE_GFC_UINTEGER_1 && HAVE_GFC_INTEGER_16`.

## Integration Points
These routines are used when the compiler lowers `MINLOC` on fixed-length character arrays and requests 16-byte result indices. They integrate with the same descriptor ABI as numeric variants but depend on an explicit character length parameter from the caller.

## Risks
Correctness depends on the lexical comparison helper matching Fortran character ordering for the storage kind. Source strides must be multiplied by `len`, so descriptor or length mismatches can corrupt traversal badly. String comparison cost is proportional to `len`, making this variant more expensive than numeric ones on long elements.

## Test/Build Signals
This file should compile only when character kind-1 storage and 16-byte integer indices are available. Useful tests cover equal prefixes, differing tail characters, `back` tie behavior on identical strings, all-false masks, empty extents, and non-unit character lengths.
