# Research: sources/llvm-project/libcxx/include/__algorithm/sample.h

## Purpose
Implements `std::sample`, selecting up to `n` elements from a population using a uniform random number generator while preserving output through the sample iterator.

## Important APIs/Data Structures
Internal overloads `__sample` dispatch on population iterator category and sample iterator category. The public `sample` wrapper validates that the sample iterator is not an input iterator and forwards through `_ClassicAlgPolicy`. Data structures include iterator category tags, a common distance type, and `uniform_int_distribution`.

## Control Flow
For forward population with random-access output, it uses reservoir sampling: fill the first `n` output slots, then randomly replace existing samples as more population elements arrive. For input population, it first computes/uses the unsampled size and selects elements with decreasing probability while advancing through the range. The public wrapper converts `n` to a common signed distance and moves iterators into the internal implementation.

## Dependencies
Depends on iterator operations, `min`, assertions, distance, iterator traits, `uniform_int_distribution`, `common_type`, and `move`.

## Integration Points
Provides the algorithm surface added in C++17 and works with libc++ iterator policy machinery. It integrates with the random library through URBG-compatible generator calls and distribution construction.

## Risks
Uniformity depends on exact probability and distribution bounds. Negative or overly large `n`, insufficient output capacity, and category dispatch mistakes are important edge cases. The algorithm also relies on the URBG meeting standard requirements.

## Test/Build Signals
Relevant signals are libc++ `sample` tests for statistical shape, deterministic generator traces, iterator category coverage, `n <= 0`, `n` larger than population, and assertions for invalid sample iterator categories.
