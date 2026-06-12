# Research: sources/llvm-project/libcxx/include/__random/discrete_distribution.h

## Purpose
Implements `std::discrete_distribution`, generating integer indices according to configured weights.

## Important APIs/Data Structures
Defines `discrete_distribution<_IntType>` and `param_type` containing vector `__p_`, which stores cumulative probabilities after initialization. APIs include `probabilities()`, `param()`, min/max, equality, and stream operators.

## Control Flow
Constructors collect weights, normalize them by total sum, and replace the vector with partial sums excluding the final probability. Sampling draws a uniform real and uses `upper_bound` over cumulative thresholds to select an index.

## Dependencies
Depends on `upper_bound`, `uniform_real_distribution`, vector, numeric algorithms, initializer lists, stream forward declarations, and `is_valid.h`.

## Integration Points
Part of public `<random>` and shares the vector/cumulative-distribution pattern with piecewise distributions.

## Risks
No runtime validation for negative weights or zero total weight is visible here. `max()` returns `__p_.__p_.size()`, which corresponds to the highest possible selected index after cumulative storage, not the raw weight count expression users might expect.

## Test/Build Signals
Tests should cover empty/default weights, one weight, multiple weights, initializer-list and functional constructors, probabilities reconstruction, stream round trips, and invalid integer type rejection.
