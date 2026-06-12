# Research: sources/llvm-project/libcxx/include/__random/piecewise_linear_distribution.h

## Purpose
Implements `std::piecewise_linear_distribution`, a continuous random distribution over ordered breakpoints with linearly interpolated densities. It normalizes user-provided weights into areas and densities, then samples by inverting the selected segment's cumulative distribution.

## Important APIs/Data Structures
The main template is `piecewise_linear_distribution<_RealType>` with `result_type`, nested `param_type`, constructors from iterator pairs, initializer lists, and generated breakpoints, plus `operator()`, `param`, `intervals`, `densities`, `min`, and `max`. `param_type` stores `vector<result_type> __b_` breakpoints, `__densities_`, and cumulative segment `__areas_`.

## Control Flow
Constructors fill breakpoints and densities, falling back to `[0, 1]` with flat density when fewer than two breakpoints are provided. `param_type::__init` computes trapezoid areas, normalizes cumulative areas and densities, and leaves `__areas_[0]` at zero. Sampling draws `u` from `uniform_real_distribution`, finds the segment with `upper_bound`, and either linearly maps through a flat segment or solves the quadratic inverse for a sloped segment.

## Dependencies
Uses libc++ vector, `copy_n`, `upper_bound`, `back_insert_iterator`, random type validation, `uniform_real_distribution`, `<cmath>`, and iostream forward declarations. Stream operators depend on `__save_flags` from surrounding libc++ stream support.

## Integration Points
Included by the random library surface for C++ `<random>`. It interoperates with any valid URNG checked by `__libcpp_random_is_valid_urng`, supports standard distribution serialization, and exposes `param_type` for reusable normalized state.

## Risks
Normalization assumes positive total area; zero or invalid densities can make `__sp` zero and lead to division by zero. Breakpoints are not visibly sorted or monotonic-validated in this header, so callers that violate standard preconditions can produce incorrect areas. Stream extraction trusts serialized vector sizes and swaps state only after successful extraction.

## Test/Build Signals
Build coverage should compile constructors, `operator()`, and stream operators for `float`, `double`, and `long double` where supported. Runtime tests should cover default fallback, flat and sloped density segments, serialization round trips, invalid small breakpoint lists, and deterministic output under a fixed engine.
