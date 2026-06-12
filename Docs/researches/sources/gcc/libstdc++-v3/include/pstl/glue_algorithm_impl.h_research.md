# Research: sources/gcc/libstdc++-v3/include/pstl/glue_algorithm_impl.h

## Purpose
This header is the public Parallel STL algorithm glue layer for `std`. It exposes execution-policy overloads for a wide span of standard algorithms and forwards them into PSTL backend selection and pattern-dispatch machinery.

## Important APIs/data structures
- Execution-policy overloads for search, traversal, copy/move, transform, replace/remove, unique, partition, sort, merge, set, heap, min/max, and comparison algorithms.
- Reusable helpers from `utils.h` such as `__equal_value`, `__equal_value_by_pred`, and `__no_op` appear in wrapper logic.
- Dispatch is driven by `auto __dispatch_tag = __pstl::__internal::__select_backend(...)`, whose tag carries vectorization and parallel-backend traits.

## Control flow
- Nearly every overload performs three steps: select a backend tag, normalize default predicates/operators if needed, and call a `__pattern_*` routine.
- Some wrappers are purely compositional: `all_of` and `none_of` invert `any_of`; `find` delegates to `find_if`; `find_if_not` wraps `std::not_fn`; default comparison overloads install `std::equal_to<>` or `std::minus`.
- Algorithms that can use brick-level bulk operations, such as `copy`, `move`, `fill`, and `swap_ranges`, route through `__pattern_walk*_brick` helpers instead of element-wise walkers.

## Dependencies
- Includes `execution_defs.h`, `utils.h`, `algorithm_fwd.h`, and `numeric_fwd.h`.
- Depends heavily on undeclared-here `__pattern_*`, `__brick_*`, and backend-selection facilities supplied by PSTL internal headers.
- Uses standard library function objects such as `std::equal_to`, `std::plus`, `std::minus`, and `std::not_fn`.

## Integration points
- This file is where PSTL functionality enters namespace `std` for algorithms.
- It integrates with numeric PSTL support via `numeric_fwd.h`; `count` and `count_if` explicitly note their relationship to transform-reduce style machinery.
- It is included transitively by `glue_execution_defs.h`, making algorithm overloads available when execution policy support is enabled.

## Risks
- Behavior depends on correctness of backend selection and pattern implementations that are not defined here; a wrong tag would silently route to the wrong execution strategy.
- Some overloads forward to other `std` execution-policy overloads instead of directly calling a pattern, so mistakes in overload resolution or missing policy support could produce recursion or compilation failures.
- The file is very large and repetitive, which raises maintenance risk when the standard algorithm surface evolves.

## Test/build signals
- Header-only implementation with a classic include guard; no standalone build target is visible here.
- Compile success requires matching declarations in internal PSTL headers for every referenced `__pattern_*` symbol.
- The file shows broad API coverage, so any PSTL build/test suite should treat it as a key compile-coverage header for execution-policy algorithm overloads.
