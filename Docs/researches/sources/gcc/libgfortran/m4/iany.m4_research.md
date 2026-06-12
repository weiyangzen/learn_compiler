# Research: sources/gcc/libgfortran/m4/iany.m4

## Purpose
`iany.m4` generates the bitwise reduction intrinsic `IANY`. It specializes the generic integer reduction macros with bitwise-OR semantics.

## Important APIs/data structures
- Includes `iparm.m4` and `ifunction.m4`.
- Expands `ARRAY_FUNCTION`, `MASKED_ARRAY_FUNCTION`, and `SCALAR_ARRAY_FUNCTION`.
- Uses `result = 0` as the bitwise-OR identity and `result |= *src` as the per-element update.

## Control flow
- Generated code initializes the accumulator to zero and ORs in each selected element.
- Masked and scalar-mask behavior is delegated to the shared `ifunction.m4` framework.

## Dependencies
- Depends on `ifunction.m4` for descriptor traversal, result allocation, and mask handling.
- Generated code includes `libgfortran.h`.

## Integration points
- Complements `IALL` inside the integer reduction intrinsic family.
- Shares symbol-generation and result-shape conventions with the rest of the shared array-function templates.

## Risks
- As with `IALL`, behavior for empty and masked inputs is largely determined by the common macro framework rather than this local file.
- Template brevity makes semantic review dependent on understanding the included support macros.

## Test/build signals
- Target integer-kind support controls how many concrete functions are emitted.
- Runtime coverage should verify the zero-identity behavior for empty and fully masked inputs.
