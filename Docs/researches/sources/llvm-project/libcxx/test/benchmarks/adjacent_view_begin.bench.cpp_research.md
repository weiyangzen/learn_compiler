# Research: sources/llvm-project/libcxx/test/benchmarks/adjacent_view_begin.bench.cpp

## Purpose
Benchmarks `std::views::adjacent<N>::begin()` for full and empty ranges across multiple adjacency arities.

## Important APIs/Data Structures
Defines `BM_adjacent_full<N>` and `BM_adjacent_empty<N>`, registers many `BENCHMARK` cases, and uses `std::vector<int>` with `std::views::adjacent<N>`.

## Control Flow
Each benchmark constructs an input vector, creates an adjacent view, repeatedly calls `view.begin()`, and hides the iterator with `DoNotOptimize`. Registrations cover N from 2 through 10, plus 100 and 1000.

## Dependencies
Requires C++23 adjacent views, Google Benchmark, `<ranges>`, `<vector>`, and related standard headers.

## Integration Points
Part of libc++ ranges benchmark coverage for view begin overhead.

## Risks
Large N values stress template instantiation and begin-time iterator setup. Setup is outside the measured loop, so results isolate begin calls.

## Test/Build Signals
Signals include C++23 benchmark compilation and successful registration/execution for all full and empty cases.
