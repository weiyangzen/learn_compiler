# Research: sources/gcc/libgfortran/m4/iall.m4

## Purpose
`iall.m4` generates the bitwise reduction intrinsic `IALL`, including plain, masked, and scalar-mask variants. It plugs bitwise-AND semantics into the generic integer array-function framework.

## Important APIs/data structures
- Includes `iparm.m4` and `ifunction.m4`.
- Uses:
  - `ARRAY_FUNCTION(0, ..., result &= *src, ...)`
  - `MASKED_ARRAY_FUNCTION(0, ..., result &= *src, ...)`
  - `SCALAR_ARRAY_FUNCTION(0)`
- Initializes the reduction with `-1`, the all-bits-set identity for bitwise AND.

## Control flow
- Generated code initializes the accumulator to all ones and ANDs each participating element into it.
- Masked variants rely on the common framework to skip elements whose logical mask is false.
- Scalar-mask generation likely forwards to plain behavior when the scalar mask is true and returns the identity when false, per the shared macro logic.

## Dependencies
- Depends on the generic integer-array reduction machinery in `ifunction.m4`.
- Generated code uses `libgfortran.h` types and descriptor helpers.

## Integration points
- Part of the integer transformational intrinsic family alongside `IANY` and other reduction generators.
- Symbol names, mask behavior, and descriptor handling come from the shared framework rather than local code.

## Risks
- The choice of `-1` as identity assumes two’s-complement style all-bits-set behavior across supported integer kinds.
- Most runtime semantics are inherited, so framework changes can alter mask or empty-array behavior unexpectedly.

## Test/build signals
- Build output depends on configured integer-kind support.
- Runtime tests should include empty inputs and masked cases to confirm the identity element is preserved correctly.
