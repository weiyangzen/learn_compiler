# Research: sources/llvm-project/libcxx/include/__algorithm/all_of.h

## Purpose
Implements `std::all_of` through a projection-aware helper that delegates to `__any_of` with a negated predicate.

## Important APIs/Data Structures
- Important visible symbols and knobs include macros: `_LIBCPP___ALGORITHM_ALL_OF_H`.
- Core data structures are iterator/sentinel pairs, predicates or comparators, projection objects, and libc++ internal traits/result types.

## Control Flow
Public algorithm overloads build identity projections or default comparators, then delegate to internal helpers that scan, compare, copy, or fill ranges according to iterator category and available optimized paths.

## Dependencies
- Direct includes: `__algorithm/any_of.h`, `__config`, `__functional/identity.h`, `__type_traits/invoke.h`, `__utility/forward.h`, `__utility/move.h`, `__undef_macros`.
- Depends on libc++ configuration macros, namespace/header guard conventions, and the internal headers listed above.

## Integration Points
- Integrated through libc++ internal headers and public standard headers such as `<algorithm>`.

## Risks
Main risks are standard conformance regressions, incorrect iterator category dispatch, constexpr/debug-mode mismatches, and optimized paths that differ from the generic algorithm.

## Test/Build Signals
- libc++ algorithm conformance tests across language modes, iterator categories, constexpr contexts, and hardening/debug configurations are the primary signal.
