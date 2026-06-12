# Research: sources/llvm-project/libcxx/include/__cxx03/__random/piecewise_linear_distribution.h

## Purpose
Implements `std::piecewise_linear_distribution`, sampling over intervals whose density changes linearly between supplied boundary weights.

## Important APIs/Data Structures
Defines `piecewise_linear_distribution<_RealType>` and nested `param_type` with boundaries, normalized boundary densities, and cumulative interval areas. It supports default, iterator, and unary-operation construction, `intervals`, `densities`, `param`, min/max, generation, equality, and streaming.

## Control Flow
Initialization computes trapezoid areas for each interval, sums them, normalizes cumulative interval starts, and scales all boundary densities by the total area. Generation samples a uniform value, locates an interval via `upper_bound`, subtracts the interval cumulative start, and either performs a linear inversion for equal adjacent densities or solves the quadratic CDF inverse with `sqrt`.

## Dependencies
Includes `copy_n`, `upper_bound`, `back_insert_iterator`, random validation, `uniform_real_distribution`, `cmath`, `vector`, and `iosfwd`.

## Integration Points
Shares the same distribution conventions and vector serialization strategy as `piecewise_constant_distribution`, but stores one density per boundary. It is included by the random facade for piecewise user-defined distributions.

## Risks
Invalid intervals or all-zero weights can lead to divide-by-zero or invalid square-root inputs. The inverse-CDF formula is numerically sensitive when adjacent densities are nearly equal, so the explicit equal-density branch matters.

## Test/Build Signals
Test default behavior, both constructor families, normalization of cumulative areas, deterministic sampling for flat and sloped densities, stream round-trip, equality, and degenerate inputs covered by the standard test suite.
