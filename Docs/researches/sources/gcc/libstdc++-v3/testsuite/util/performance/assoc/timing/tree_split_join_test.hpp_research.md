# Research: sources/gcc/libstdc++-v3/testsuite/util/performance/assoc/timing/tree_split_join_test.hpp

## Purpose
Measures the cost of splitting and rejoining tree containers, with a PBDS-native fast path and a generic fallback that rebuilds the second half manually.

## Important APIs/Data Structures
- `detail::split_join_functor<Cntnr, Support_Split_Join>` has a native specialization using `split` and `join`.
- The `false` specialization simulates split/join by copying the upper half to `other`, erasing it from the original, then reinserting.
- `tree_split_join_test<Support_Split_Join>` carries the test size sweep state.

## Control Flow
- The driver iterates container sizes from `m_vn` to `m_vm` in steps of `m_vs`.
- For each size it constructs and fills a fresh container with sequential values.
- The timed functor repeatedly locates the midpoint iterator, separates the upper half, and restores the original structure using either PBDS APIs or generic container operations.
- Raw timing results are emitted without per-element normalization.

## Dependencies
- `timing_test_base.hpp` for repeated timing.
- `xml_formatter.hpp` and `string_form.hpp` for reporting.
- `<iterator>` for midpoint advancement.

## Integration Points
- Native mode requires a PBDS container with `split(key, other)` and `join(other)`.
- Fallback mode only requires iterator construction from a range, `erase(first,last)`, and range insertion.
- The benchmark is meant to slot into the same XML result consumer as other performance tests.

## Risks
- The fallback measures a different algorithmic path than PBDS split/join, so cross-container comparisons are approximate.
- Midpoint selection uses `size() / 2` and dereferences that iterator; empty containers would be invalid, so callers rely on positive size ranges.
- The native `split(*mid_it, other)` uses the midpoint value as the split key, which may behave differently for duplicate-key or custom-order scenarios.

## Test/Build Signals
- Header-only template code with no standalone test driver.
- Successful integration is indicated by compilation against the target container API and XML output generation.
- Lack of normalization means downstream tooling must know this test reports whole-operation cost instead of per-item cost.
