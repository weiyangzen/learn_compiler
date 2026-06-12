# Research: sources/llvm-project/compiler-rt/lib/builtins/fp_div_impl.inc

## Purpose
Provides the shared Newton-Raphson soft-float division engine used by single, double, and quad division wrappers.

## Important APIs/Data Structures
Defines `__divXf3__` over precision-selected `fp_t`, `rep_t`, `half_rep_t`, significand masks, and iteration macros `NUMBER_OF_HALF_ITERATIONS`/`NUMBER_OF_FULL_ITERATIONS`.

## Control Flow
The implementation classifies special operands, normalizes denormals, computes the quotient sign and exponent, estimates the reciprocal of the divisor, refines it with half-width and full-width Newton-Raphson iterations, computes quotient/error bits, rounds to nearest-even, and handles overflow/underflow packing.

## Dependencies
Depends on `fp_lib.h`; includers provide precision and iteration-count macros.

## Integration Points
Included by `divsf3.c`, `divdf3.c`, and `divtf3.c` in this work item.

## Risks
The template has dense error-bound assumptions; changing iteration counts, truncation points, or sticky-bit calculations can break correct rounding. Denormal and boundary exponent paths need special care.

## Test/Build Signals
Build signals are successful specialization for single/double/quad. Tests should include exhaustive or randomized comparisons against hardware/high-precision references, with emphasis on subnormals and halfway cases.
