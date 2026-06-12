# Research: sources/llvm-project/compiler-rt/lib/asan/tests/asan_racy_double_free_test.cpp

## Purpose
This standalone pthread test intentionally races two threads freeing the same set of heap pointers. It exercises ASan's double-free detection under concurrent deallocation.

## Important APIs/Data Structures
The file defines `const int N = 1000`, global pointer array `x[N]`, worker functions `Thread1` and `Thread2`, and a plain `main`.

## Control Flow
`main` allocates 1000 chunks, starts two pthreads, and both workers iterate over the same pointer array calling `free`. Each worker logs its function name and index, then the main thread joins both.

## Dependencies
It depends on `pthread.h`, `stdlib.h`, `stdio.h`, malloc/free interception, and a harness that expects ASan to report a double-free rather than normal completion.

## Integration Points
This is a targeted concurrency reproducer rather than a gtest source. It complements allocator and double-free tests in the broader ASan suite.

## Risks
The race is intentionally nondeterministic; scheduling determines exactly which free operation reports first. Heavy stderr logging may affect timing but also helps trace progress.

## Test/Build Signals
The useful runtime signal is an ASan double-free report during concurrent frees. Clean exit would be suspicious for an ASan-enabled run of this test.
