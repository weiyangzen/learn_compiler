# Research: sources/llvm-project/libcxx/include/__functional/identity.h

## Purpose
This header defines libc++'s internal identity function object and the public C++20 `std::identity`.

## Important APIs/Data Structures
`__identity` perfectly forwards its argument and marks itself transparent. `identity` is the public C++20 counterpart with lifetime-bound annotation. `__is_identity<T>` identifies identity objects and reference wrappers around identity objects.

## Control Flow
There is no branching control flow. The call operators return `std::forward<T>(t)` so value category is preserved.

## Dependencies
It depends on functional forward declarations, `integral_constant`, and forwarding utilities.

## Integration Points
Search, ranges, and algorithm internals use identity as a default projection. `default_searcher.h` constructs `__identity` projections for `__search_impl`.

## Risks
The main risk is losing perfect forwarding or transparent-comparator/projector properties. `__is_identity` specializations for `reference_wrapper` depend on forward declarations being available.

## Test/Build Signals
Tests should cover `std::identity` availability in C++20, value-category preservation, transparent marker presence, use through `reference_wrapper`, and algorithms using identity projections.
