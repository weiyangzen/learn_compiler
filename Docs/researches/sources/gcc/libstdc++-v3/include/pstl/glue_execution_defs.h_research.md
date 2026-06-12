# Research: sources/gcc/libstdc++-v3/include/pstl/glue_execution_defs.h

## Purpose
This header publishes PSTL execution-policy types and traits into `std` and `std::execution`. It is the user-facing bridge that turns internal PSTL execution definitions into standard-library names.

## Important APIs/data structures
- Re-exports `is_execution_policy` and, when available, `is_execution_policy_v`.
- Re-exports policy classes `sequenced_policy`, `parallel_policy`, `parallel_unsequenced_policy`, and implementation-defined `unsequenced_policy`.
- Re-exports predefined policy objects `seq`, `par`, `par_unseq`, and `unseq`.

## Control flow
- There is no runtime control flow; this file is a namespace and alias layer.
- A special Intel-compiler branch defines `is_execution_policy_v` locally instead of importing the variable template, which avoids compiler-specific issues.
- After publishing names, it includes algorithm, numeric, and backend implementation headers so a consumer gets the concrete PSTL overload set.

## Dependencies
- Includes `<type_traits>` and internal `execution_defs.h`.
- Pulls in `algorithm_impl.h`, `numeric_impl.h`, and `parallel_backend.h` at the end.
- Assumes the internal `__pstl::execution` namespace already defines the policy types and objects.

## Integration points
- This is the narrow user entry point for PSTL execution support under `std`.
- The terminal includes connect policy definitions with the actual algorithm/numeric implementations and the selected backend.
- Code including this header gets both type aliases and the implementation-bearing overload headers in one place.

## Risks
- Backend availability is not handled locally; later inclusion of `parallel_backend.h` can still fail if configuration macros are wrong.
- The file exports non-standard `unseq` names into `std::execution`, which is intentional here but is still an implementation-defined extension point.
- If internal execution definitions drift from standard naming, the alias layer would expose incompatible API.

## Test/build signals
- Entirely compile-time, with no object emission expected.
- Successful inclusion depends on variable-template feature macros such as `_PSTL_CPP14_VARIABLE_TEMPLATES_PRESENT`.
- Because it ends by including major PSTL implementation headers, it is a strong umbrella-header compile signal.
