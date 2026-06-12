# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.heap.operations/sort.heap/complexity.pass.cpp

## Purpose
Checks complexity characteristics of classic `std::sort_heap`.

## Important APIs/Data Structures
Defines global `Stats` and instrumented `MyInt` to count comparisons, copies, and moves. Uses `std::shuffle`, `std::make_heap`, `std::sort_heap`, and `std::is_sorted`.

## Control Flow
`main()` builds a vector of `MyInt` values up to `1 << 20`. For powers of two from `2^10` through `2^20`, it shuffles, heapifies, resets counters, sorts the heap, and checks copy, move, comparison, and sortedness limits.

## Dependencies
Uses `<random>`, `<vector>`, `<algorithm>`, and `test_macros.h` for `LIBCPP_ASSERT` and hardening-mode handling.

## Integration Points
Tracks libc++ implementation complexity and debug-hardening comparison overhead for heap sorting.

## Risks
The numeric bounds encode current implementation behavior and may need adjustment after valid algorithmic changes. The test is performance-sensitive because it uses large vectors.

## Test/Build Signals
Unsupported in C++03 and C++11. `LIBCPP_ASSERT` enforces zero copies, bounded moves, bounded comparisons, and sorted output.
