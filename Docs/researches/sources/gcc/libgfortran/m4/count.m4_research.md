# Research: sources/gcc/libgfortran/m4/count.m4

## Purpose
`count.m4` generates the `COUNT` intrinsic for logical arrays by plugging counting semantics into the shared logical-array function scaffold.

## Important APIs/data structures
- Includes `iparm.m4` and `ifunction_logical.m4`.
- Expands `ARRAY_FUNCTION(0, init, body, tail)` with `result = 0` and `if (*src) result++;`.

## Control flow
- Generation emits implementations for configured logical/result kinds.
- Generated runtime code initializes an integer accumulator to zero and increments it for each true logical element encountered during descriptor traversal.

## Dependencies
- Structural descriptor traversal, rank reduction, and prototype generation come from shared macros in `ifunction_logical.m4`.
- Generated code includes `libgfortran.h` for type and descriptor support.

## Integration points
- Part of the same reduction-template family as `ALL` and `ANY`.
- Output type and symbol naming are driven by the parameterization supplied by `iparm.m4`.

## Risks
- The file itself is simple, but correctness depends on the shared logical reduction scaffold handling masks, empty extents, and result descriptors properly.
- Any change to result type widths or macro parameter conventions can affect generated ABI without obvious local changes.

## Test/build signals
- Template expansion is gated by configured kind availability.
- Runtime validation is expected through intrinsic behavior tests rather than direct testing of the M4 source.
