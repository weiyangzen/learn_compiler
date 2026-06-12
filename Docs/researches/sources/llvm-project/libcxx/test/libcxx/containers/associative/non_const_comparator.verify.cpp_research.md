# Research: sources/llvm-project/libcxx/test/libcxx/containers/associative/non_const_comparator.verify.cpp

## Purpose
Checks that libc++ warns when ordered associative containers receive a comparator that is callable only as non-const.

## Important APIs/Data Structures
Defines `BadCompare` with a non-const templated call operator. Uses `std::__is_invocable_v` to prove const invocation fails while non-const invocation succeeds.

## Control Flow
Function `f` instantiates set, multiset, map, and multimap with `BadCompare`; expected warnings are attached to implementation header locations for set and map paths.

## Dependencies
Includes `<__type_traits/invoke.h>`, `<map>`, and `<set>`. Requires `diagnose-if-support` and excludes C++03.

## Integration Points
Integrates comparator requirements with libc++ declaration diagnostics for ordered associative containers.

## Risks
Warnings are expected at header locations, so line mapping can be brittle. The test covers type instantiation, not runtime ordering behavior.

## Test/Build Signals
Verify mode expects two set-path and two map-path warnings: `the specified comparator type does not provide a viable const call operator`.
