# Research: sources/llvm-project/libcxx/test/std/containers/container.adaptors/flat.map/helpers.h

## Purpose
Provides shared helper routines for flat_map tests, especially invariant checking and exception-guarantee probes for modifiers.

## Important APIs/Data Structures
Exports `check_invariant`, `check_possible_values`, `test_emplace_exception_guarantee`, `test_insert_range_exception_guarantee`, and `test_erase_exception_guarantee`. It relies on helper containers such as `EmplaceUnsafeContainer`, `ThrowOnEraseContainer`, `ThrowOnMoveContainer`, and `TransparentComparator` from the parent helper header.

## Control Flow
`check_invariant` confirms key/value size equality, sorted keys, and no adjacent equivalent keys. The exception helpers construct maps with strong and weak exception-safety containers, invoke a supplied lambda, catch injected failures, and assert either unchanged storage or libc++'s clear-on-failure behavior while preserving invariants.

## Dependencies
Depends on `<flat_map>`, `<algorithm>`, `<ranges>`, vectors, strings, parent `flat_helpers.h`, `test_allocator.h`, and `test_macros.h`.

## Integration Points
This header is included by flat_map modifier, lookup, and multimap constructor tests that need transparent comparators, possible-value validation, or invariant recovery checks.

## Risks
Because it encodes libc++-specific recovery expectations with `LIBCPP_ASSERT`, misuse in portable tests could overconstrain other implementations. It also assumes helper containers accurately model throwing emplacement/erase/move behavior.

## Test/Build Signals
Header-only test support; no standalone lit entry point. Its build signal comes from all including `.pass.cpp` and `.compile.pass.cpp` files.
