# Research: sources/llvm-project/libcxx/include/__numeric/pstl.h

## Purpose
Provides experimental Parallel STL execution-policy overloads for numeric algorithms when PSTL support and C++17 are enabled.

## Important APIs/data structures
The file defines execution-policy overloads for `reduce` and `transform_reduce`. It dispatches through `__pstl::__dispatch` using backend tags such as `__pstl::__reduce`, `__pstl::__transform_reduce`, and `__pstl::__transform_reduce_binary`.

## Control flow
Each overload SFINAEs on `is_execution_policy_v`, verifies forward iterator requirements, selects a PSTL implementation for the current configuration and policy, and invokes it through `__pstl::__handle_exception` with moved iterators, initial value, and operations.

## Dependencies
It depends on PSTL backend/dispatch/exception handling, execution policy traits, iterator concept checks, default operations, identity, and move/forward utilities.

## Integration points
Included by `<numeric>` to add policy overloads beside sequential numeric algorithms. Actual parallel/vector behavior is supplied by PSTL backends.

## Risks
Only participates when `_LIBCPP_HAS_EXPERIMENTAL_PSTL` is enabled. Forward-iterator constraints differ from sequential input-iterator overloads. Parallel reductions can reorder operations, so non-associative operations can produce different results.

## Test/build signals
Tests should cover policy SFINAE, iterator category diagnostics, backend dispatch selection, exception handling behavior, default plus/multiplies overloads, and disabled-PSTL builds.
