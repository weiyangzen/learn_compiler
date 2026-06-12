# Research: sources/gcc/libstdc++-v3/include/pstl/utils.h

## Purpose
This header provides small shared PSTL utilities for exception handling, compile-time conditional invocation, and reusable predicate adapters. It is a common support layer used by both public glue headers and internal implementations.

## Important APIs/data structures
- `__except_handler` enforces PSTL parallel-algorithm exception policy.
- Conditional invocation helpers `__invoke_if`, `__invoke_if_not`, and `__invoke_if_else`.
- Predicate/value adapters `__no_op`, `__reorder_pred`, `__equal_value_by_pred`, `__equal_value`, and `__not_equal_value`.
- `__cmp_iterators_by_values` picks one of two iterators based on value comparison with tie handling by position.

## Control flow
- `__except_handler` rethrows `std::bad_alloc` and terminates on all other exceptions, matching the standard’s parallel-algorithm exception model.
- Conditional invocation helpers compile away one branch entirely through `std::true_type`/`std::false_type` dispatch.
- Predicate wrappers close over values or reorder arguments so higher-level algorithms can reuse standard-looking predicates in internal contexts.

## Dependencies
- Includes `<new>` and `<type_traits>`.
- Uses `std::bad_alloc`, `std::__terminate`, `std::forward`, and placement-new-related declarations.
- Consumers rely on these helpers without needing their own local lambda boilerplate.

## Integration points
- Used directly by glue headers, SIMD utilities, numeric code, and backend helpers.
- `__except_handler` is the common wrapper around backend parallel operations that may throw.
- Predicate adapters simplify public-to-internal translation in `glue_algorithm_impl.h`.

## Risks
- Terminating on non-`bad_alloc` exceptions is standard-conforming for parallel algorithms, but still a sharp behavioral edge for users expecting propagation.
- `__cmp_iterators_by_values` assumes comparable iterators with `<` and dereference semantics.
- Because these helpers are so widely reused, small changes can have broad behavioral impact.

## Test/build signals
- Lightweight header with high transitive importance.
- Exception-policy tests should explicitly verify `bad_alloc` propagation versus termination for other exceptions in parallel contexts.
- Predicate-adapter behavior is deterministic and suitable for focused unit tests.
