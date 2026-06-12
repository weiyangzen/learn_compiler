# Research: sources/gcc/libstdc++-v3/testsuite/util/debug/unordered_checks.h

## Purpose
This header supplies negative-test helpers for debug-mode unordered containers, focusing on local iterator invalidation and misuse.

## Important APIs/Data Structures
- Utility types `CopyableValueType`, `generate_unique`, and `KeyExtractor`.
- Container fillers `fill_container` and `fill_and_get_local_iterator`.
- Negative-test helpers such as `use_erased_local_iterator`, `use_invalid_local_iterator`, `invalid_local_iterator_arrow_operator`, copy/move construction and assignment variants, increment tests, comparison tests, and `invalid_local_iterator_range`.

## Control Flow
- Helpers populate a container, obtain a non-empty bucket-local iterator, then invalidate it via erase or clear and continue using it.
- Other helpers force invalid iteration by incrementing past valid positions or inserting with an iterator/range from the wrong validity state.

## Dependencies
- Includes `testsuite_hooks.h`.

## Integration Points
- Included by unordered-container debug tests that instantiate these templates on concrete `unordered_set`/`unordered_map` types.

## Risks
- The helpers assume a bucket with elements exists; they depend on the population routine and hash distribution to make that true.
- They are meaningful only in debug/instrumented builds that diagnose iterator misuse.

## Test/Build Signals
- Standalone success is not the goal; the invalid operations are supposed to trip debug diagnostics in consuming tests.
- Compile success confirms the local-iterator APIs match the helper expectations.
