# Research: sources/llvm-project/libcxx/include/__random/piecewise_constant_distribution.h

## Purpose
Implements `std::piecewise_constant_distribution`, generating real values across intervals according to configured piecewise-constant densities.

## Important APIs/Data Structures
Defines `piecewise_constant_distribution<_RealType>` and nested `param_type` with interval boundaries `__b_`, densities `__densities_`, and cumulative areas `__areas_`. APIs include `intervals()`, `densities()`, `param()`, min/max, equality, assignment, and stream operators.

## Control Flow
Constructors build interval boundaries and weights from iterators, initializer lists, or a unary function over interval midpoints. `__init` normalizes areas, computes partial sums, corrects rounding on the final density, and converts area masses into densities by dividing by interval width. Sampling draws a uniform value, finds the containing cumulative area with `upper_bound`, and maps the residual area into the selected interval.

## Dependencies
Depends on vector, `copy_n`, `upper_bound`, `back_insert_iterator`, `uniform_real_distribution`, numeric algorithms, initializer lists, `ptrdiff_t`, `is_valid.h`, and stream forward declarations.

## Integration Points
Part of public `<random>` and structurally related to other piecewise and discrete distributions that store cumulative probabilities.

## Risks
Runtime validation of sorted boundaries, positive widths, nonnegative weights, and positive total area is not visible here. `min()` and `max()` assume the parameter object has at least the default boundary pair.

## Test/Build Signals
Tests should cover default construction, iterator and function constructors, initializer-list boundaries, density normalization, stream round trips, edge intervals, and invalid real type rejection.
