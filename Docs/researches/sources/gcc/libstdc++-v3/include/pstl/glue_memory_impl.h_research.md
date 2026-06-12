# Research: sources/gcc/libstdc++-v3/include/pstl/glue_memory_impl.h

## Purpose
This header defines the execution-policy overloads for uninitialized construction, destruction, copy, and move operations. It adapts public `std` APIs onto PSTL backend dispatch and chooses optimized paths based on type traits.

## Important APIs/data structures
- Defines the overloads declared in `glue_memory_defs.h`.
- Uses `__select_backend` to build a dispatch tag and `decltype(__dispatch_tag)::__is_vector` to choose vector-capable bricks.
- Uses `__invoke_if_else` and `__invoke_if_not` from `utils.h` to branch on type traits such as trivial copyability, trivial destructibility, arithmetic-ness, and default-constructibility.

## Control flow
- Copy/move overloads first classify source and destination value types; trivial types use brick-level `copy`/`copy_n`, while non-trivial types use per-element placement `new`.
- Fill/value-construction overloads similarly split into bulk fill for arithmetic or trivially constructible values versus element-wise placement construction.
- Destruction and default construction short-circuit entirely for trivial types, avoiding unnecessary walks.

## Dependencies
- Includes `utils.h`, `algorithm_fwd.h`, and `execution_impl.h`.
- Relies on internal walkers such as `__pattern_walk1`, `__pattern_walk2`, `__pattern_walk*_brick`, and brick helpers like `__brick_copy`, `__brick_fill`, and `__brick_fill_n`.
- Uses standard iterator traits, `std::conjunction`, `std::is_trivially_*`, `std::is_arithmetic`, `std::move`, and placement `new`.

## Integration points
- Serves as the implementation half of the public memory-overload declarations.
- Bridges public namespace `std` memory algorithms to backend-dispatched PSTL patterns selected by execution policy and iterator properties.
- Integrates with vectorized paths indirectly through brick helpers and backend tag traits.

## Risks
- Exception safety is delicate for non-trivial element construction; this header performs construction but leaves rollback behavior to lower layers or callers.
- The optimization conditions for trivial copy/move use copyability/default-constructibility checks that must stay aligned with object-lifetime rules.
- Incorrect backend selection for output iterators could route non-random-access destinations into vector-style code that assumes indexing.

## Test/build signals
- Header-only template definitions, so compile tests across type-trait combinations are important.
- The file exposes clear specialization boundaries: trivial vs non-trivial, arithmetic vs non-arithmetic, and `_n` vs range variants.
- Build success requires internal pattern APIs from `execution_impl.h` and `algorithm_fwd.h` to match the exact call signatures used here.
