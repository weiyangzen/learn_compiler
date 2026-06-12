# Research: sources/gcc/libstdc++-v3/testsuite/util/common_type/priority_queue/common_type.hpp

## Purpose
This header defines the family of PBDS priority-queue container types used by tests and benchmarks.

## Important APIs/Data Structures
- `pq_common_types<Value_Type, Cmp_Fn, _Alloc>`.
- Internal aliases for `pairing_heap_t`, `binomial_heap_t`, `rc_binomial_heap_t`, `binary_heap_t`, and `thin_heap_t`.
- Public typelists `performance_tl`, `regression_tl`, `performance_min_tl`, and `regression_min_tl`, all currently identical.

## Control Flow
- Compile-time only: it creates a `__gnu_cxx::typelist::create5` over the five PBDS heap implementations and exposes that typelist under several names.

## Dependencies
- Includes `<ext/pb_ds/detail/type_utils.hpp>`, `<ext/pb_ds/priority_queue.hpp>`, and `<ext/typelist.h>`.

## Integration Points
- Performance and regression drivers instantiate the typelists produced here to exercise multiple heap implementations uniformly.

## Risks
- Because all four public typelists alias the same list, callers expecting a smaller "min" set do not currently get one.
- Adding or reordering heap types changes benchmark coverage and output ordering.

## Test/Build Signals
- No runtime logic.
- Dependent PBDS priority-queue tests and benchmarks validate successful instantiation.
