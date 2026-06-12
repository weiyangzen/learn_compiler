# Research: sources/llvm-project/libcxx/test/support/test_execution_policies.h

## Purpose
Provides helpers for testing algorithms with standard execution policies and for checking execution-policy SFINAE.

## Important APIs/Data Structures
Defines `EXECUTION_POLICY_SFINAE_TEST(function)`, `test_execution_policies`, `TestIteratorWithPolicies`, and a `Bool` type convertible to `bool&`.

## Control Flow
`test_execution_policies` invokes a supplied functor with `std::execution::seq`, C++20 `unseq`, `par`, and `par_unseq`. The macro generates a trait that is false when a named function is invocable with supplied arguments.

## Dependencies
Uses `<cstdlib>`, `<exception>`, `<execution>`, `<type_traits>`, `<utility>`, and `test_macros.h`.

## Integration Points
Parallel algorithm tests include this file to run the same test body across policies and iterator categories.

## Risks
Availability and behavior of parallel policies can depend on platform library support. The SFINAE macro relies on the function name being visible in the expansion context.

## Test/Build Signals
Consuming tests pass when all relevant policies compile and produce correct algorithm results.
