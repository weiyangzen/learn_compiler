# Research: sources/gcc/libstdc++-v3/include/pstl/glue_numeric_impl.h

## Purpose
This header defines the public execution-policy numeric overloads by forwarding them into PSTL internal pattern functions. It is the namespace-`std` adapter layer for reductions, scans, and adjacent differences.

## Important APIs/data structures
- Definitions for `reduce`, `transform_reduce`, `exclusive_scan`, `inclusive_scan`, `transform_exclusive_scan`, `transform_inclusive_scan`, and `adjacent_difference`.
- Uses `__pstl::__internal::__no_op` as the identity unary projection for plain reduce/scan forms.
- Uses `__select_backend` to obtain the dispatch tag consumed by internal numeric patterns.

## Control flow
- `reduce` is normalized into `transform_reduce`, either with `std::plus` and `__no_op` or with a caller-provided binary op.
- Scan overloads normalize into `__pattern_transform_scan`; default `inclusive_scan` and `exclusive_scan` forms install `std::plus` and `__no_op`.
- `transform_inclusive_scan` without an explicit initial value peels the first element sequentially, seeds the result, then recurses into the explicit-init overload.

## Dependencies
- Includes `<functional>`, `utils.h`, and `numeric_fwd.h`.
- Depends on internal helpers `__select_backend`, `__pattern_transform_reduce`, `__pattern_transform_scan`, and `__pattern_adjacent_difference`.
- Uses standard operators like `std::plus`, `std::multiplies`, and `std::minus`.

## Integration points
- Public numeric entry point for execution-policy overloads in namespace `std`.
- Connects user-facing overloads to internal numeric pattern implementations declared in `numeric_fwd.h` and defined in `numeric_impl.h`.
- Works with whatever parallel or vector backend `__select_backend` chooses for the iterator/policy combination.

## Risks
- Numeric semantics under parallel execution can differ for non-associative operations; this header forwards custom operators without additional guards.
- The first-element peel in one `transform_inclusive_scan` overload introduces a sequential prefix that must stay consistent with standard semantics.
- Custom iterators or projections that are expensive or stateful may behave differently depending on downstream backend chunking.

## Test/build signals
- Header-only forwarding layer, so compile and semantic tests should target overload normalization.
- The explicit handling of empty ranges in `adjacent_difference` and peeled inclusive scans are high-signal edge cases for unit tests.
- Because this file depends only on forward declarations plus backend selection, it is a strong API-adapter smoke-test header.
