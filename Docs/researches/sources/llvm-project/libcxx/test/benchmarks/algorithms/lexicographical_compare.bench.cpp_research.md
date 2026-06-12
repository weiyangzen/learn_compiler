# Research: sources/llvm-project/libcxx/test/benchmarks/algorithms/lexicographical_compare.bench.cpp

## Purpose
Benchmarks worst-case classic and ranges lexicographical comparison where equal ranges force a full scan.

## Important APIs/Data Structures
Defines `bm_lexicographical_compare<T>` and `bm_ranges_lexicographical_compare<T>`, registered for unsigned char, signed char, and int over sizes 8 through `1 << 20`.

## Control Flow
Each benchmark builds two equal vectors, repeatedly calls the target algorithm, and uses `DoNotOptimize` on inputs and result.

## Dependencies
Uses `<algorithm>`, `<vector>`, Google Benchmark, and C++20 ranges for the ranges algorithm.

## Integration Points
Part of libc++ algorithm benchmark coverage for lexicographical comparison and byte-wise optimizations.

## Risks
Equal data measures full traversal but not early exits. Character cases may use specialized paths unlike `int`.

## Test/Build Signals
Signals include C++20+ benchmark compilation and six registered cases across the expected size range.
