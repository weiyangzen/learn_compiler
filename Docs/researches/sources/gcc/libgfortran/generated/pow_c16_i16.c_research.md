# Research: sources/gcc/libgfortran/generated/pow_c16_i16.c

## Purpose
`pow_c16_i16` is the generated `COMPLEX(16)`-base helper for the Fortran power operator when the exponent is `INTEGER(16)`. It evaluates `a ** b` at runtime with binary exponentiation so descriptor-free complex exponentiation stays in libgfortran instead of expanding into repeated multiplies in the caller.

## Important APIs/Data Structures
- `pow_c16_i16(GFC_COMPLEX_16 a, GFC_INTEGER_16 b)` is the exported scalar entry point.
- `GFC_COMPLEX_16` holds both the running result `pow` and the squaring base `x`, while `GFC_INTEGER_16` stores the signed exponent and `GFC_UINTEGER_16` is used for the shifted, non-negative loop counter.
- `export_proto(pow_c16_i16)` exposes the symbol through the libgfortran runtime interface.
- The function uses only local scalars, so there are no descriptor dependencies in this specialization.

## Control Flow
The routine copies the inputs into local `x` and `n`, initializes `pow` to complex one, and returns immediately when the exponent is zero. For negative exponents it negates `n` into the unsigned loop counter and replaces `x` with `1 / x`, converting the problem into a reciprocal positive-exponent power. It then runs the standard binary-exponentiation loop: multiply `pow` by `x` when the low bit of `u` is set, shift `u`, square `x` when more bits remain, and stop when the exponent has been consumed.

## Dependencies
This file depends only on `libgfortran.h` for the `GFC_COMPLEX_16` and `GFC_INTEGER_16` typedefs plus the export macro. All arithmetic is performed with the compiler's complex operators, so there is no explicit call into the math library from this helper even though the generated code still relies on the target complex ABI.

## Integration Points
The GCC front end can emit calls to `pow_c16_i16` for runtime `COMPLEX(16)` `**` operations whose exponent type is `INTEGER(16)`. The symbol is part of the scalar support library used by generated Fortran code, and it complements the integer and unsigned power helpers in the same generated directory.

## Risks
Negative exponents force an immediate reciprocal, so `0 ** negative` turns into a division by zero at runtime instead of being prevalidated here. Repeated squaring can overflow or accumulate rounding error in both magnitude and phase, and the helper does not special-case trivial bases such as `1`, `-1`, or values on the unit circle. Because the implementation is generated from one template, any bug in the binary-exponentiation core affects every complex kind and exponent-width combination in this family.

## Test/Build Signals
This symbol is only compiled when both `HAVE_GFC_COMPLEX_16` and `HAVE_GFC_INTEGER_16` are available. Regression tests that cover zero, one, negative exponents, and reciprocal cases are the best runtime signal because the entire implementation lives in one small arithmetic loop with no descriptor scaffolding.
