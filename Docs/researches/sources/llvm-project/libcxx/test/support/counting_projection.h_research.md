# Research: sources/llvm-project/libcxx/test/support/counting_projection.h

## Purpose
Provides a C++17-and-later projection wrapper that counts how many times a ranges algorithm applies a projection.

## Important APIs/data structures
`counting_projection<Proj = std::identity>` stores a projection and an external `int*` counter. It has constructors for identity counting and custom projection counting. Deduction guides map `counting_projection(count)` to identity and `counting_projection(proj, count)` to the custom projection type.

## Control flow
`operator()(T&&)` increments the referenced counter and invokes the stored projection through `std::invoke`, perfectly forwarding the argument and returning `decltype(auto)`.

## Dependencies
Requires `TEST_STD_VER > 14`. Uses `<functional>`, `<utility>`, and `test_macros.h`.

## Integration points
Used by ranges algorithm tests to assert projection invocation counts independently from predicate counts.

## Risks
Default construction leaves `count_` null, so only constructed wrappers with a valid counter should be invoked. The count is a raw external integer and is not thread-safe.

## Test/build signals
Builds before C++17 skip the helper. Runtime assertions are not built in; tests must verify the external counter explicitly after algorithm calls.
