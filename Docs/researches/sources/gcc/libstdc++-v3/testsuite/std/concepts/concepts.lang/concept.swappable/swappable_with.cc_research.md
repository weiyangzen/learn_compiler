# Research: sources/gcc/libstdc++-v3/testsuite/std/concepts/concepts.lang/concept.swappable/swappable_with.cc

## Purpose
Validates the symmetry and value-category requirements of `std::swappable_with`.

## Important APIs/Data Structures
The core API is `std::swappable_with`; local namespaces `N1`, `N2`, and `N3` plus types `C`, `D`, and `E` create immovable, ADL-swappable, proxy-based, asymmetric, and rvalue-only swap scenarios.

## Control Flow
A series of compile-time assertions first checks basic scalar/reference cases and then walks through increasingly subtle custom swap definitions to ensure both directions and the correct value categories are required.

## Dependencies
It includes `<concepts>` only.

## Integration Points
This file enforces the mixed-type swap rules that matter for ranges algorithms and proxy iterators.

## Risks
The proxy and asymmetry cases are wording-sensitive and are easy to regress if the implementation simplifies swap detection too aggressively.

## Test/Build Signals
Compile success with all `swappable_with` assertions satisfied is the expected signal.
