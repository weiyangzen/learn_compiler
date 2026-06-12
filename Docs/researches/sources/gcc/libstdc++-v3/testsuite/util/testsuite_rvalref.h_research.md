# Research: sources/gcc/libstdc++-v3/testsuite/util/testsuite_rvalref.h

## Purpose
Provides move-aware and move-hostile helper types for testing rvalue-reference support, move-only semantics, copy counting, move validity, comparator argument passing, and exception behavior in move operations.

## Important APIs/data structures
- `rvalstruct`: move-only type with `valid` bit, deleted copy operations, move ctor/assignment, `swap`, comparisons, and `std::hash` specialization.
- `copycounter`: movable type that increments `copycount` on copies and tracks moved-from validity.
- `rvalstruct_compare_by_value`: comparator test type whose `operator<` takes operands by value.
- `throwing_move_constructor`: type whose move constructor throws.
- Free functions `swap`, `order`, comparison operators.

## Control flow
- Move operations on `rvalstruct` and `copycounter` `VERIFY` source validity, transfer value, and mark the source invalid.
- Copies of `copycounter` increment the global static `copycount`, letting tests detect unexpected copies.
- `rvalstruct_compare_by_value` intentionally copies/moves comparator operands by value so tests can validate library handling of comparator argument passing.
- `throwing_move_constructor` exists solely to exercise exception-safety paths when move construction is not noexcept.

## Dependencies
- Local `<testsuite_hooks.h>` for `VERIFY`.
- `<bits/functional_hash.h>` for hash support.

## Integration points
- Used heavily by container and algorithm move-semantics tests.
- The `std::hash<rvalstruct>` specialization allows unordered-container move tests to use the same fixture type.
- Comparator-by-value helpers tie into regressions such as libstdc++/48038.

## Risks
- Header defines `copycounter::copycount` directly, so multi-TU use must follow testsuite expectations.
- Validity checks abort on misuse, which is good for tests but unforgiving during exploratory use.
- The hash specialization in `namespace std` is test-specific and should not leak into general-purpose code.

## Test/build signals
- Requires C++11 move support.
- Mix of runtime assertions and copy-count observation makes it suitable for regression tests targeting subtle performance and semantic issues.
