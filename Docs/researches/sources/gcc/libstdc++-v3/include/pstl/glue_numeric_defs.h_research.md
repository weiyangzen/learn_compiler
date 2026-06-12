# Research: sources/gcc/libstdc++-v3/include/pstl/glue_numeric_defs.h

## Purpose
This header declares execution-policy overloads for PSTL numeric algorithms in namespace `std`. It covers reduction, scans, transform scans, and adjacent difference.

## Important APIs/data structures
- Declares `reduce` in three forms.
- Declares binary-sequence and unary-sequence forms of `transform_reduce`.
- Declares `exclusive_scan`, `inclusive_scan`, `transform_exclusive_scan`, `transform_inclusive_scan`, and `adjacent_difference`.
- All overloads are constrained with `__enable_if_execution_policy`.

## Control flow
- There is no runtime logic here; the file provides the templated public signatures only.
- Overload families distinguish default operators from explicit operators and default-initial-value forms from explicit-initial-value forms.
- Return types expose the standard numeric-algorithm convention: reduction returns a value, scans return the output iterator.

## Dependencies
- Includes only internal `execution_defs.h`.
- Uses iterator traits in the default `reduce` return type.
- Depends on later implementation headers to provide actual definitions.

## Integration points
- Pairs with `glue_numeric_impl.h`, which supplies the concrete forwarding logic.
- Exposes PSTL numeric APIs through namespace `std` using the same execution-policy gating style as other glue headers.
- Sits above `numeric_fwd.h` and `numeric_impl.h`, which carry internal pattern interfaces.

## Risks
- Numeric algorithms are sensitive to operator associativity and value category handling; these declarations expose overloads where misuse of custom operators can still compile.
- The header relies on correct overload ranking among multiple scan and transform-scan signatures.
- Any mismatch between declaration and implementation would be especially visible because many signatures are similar.

## Test/build signals
- Pure declaration header with low direct build complexity.
- Good compile tests should instantiate every overload family with explicit and default operators to catch signature regressions.
- Presence of scan APIs indicates the library expects support for both serial and backend-dispatched numeric patterns.
