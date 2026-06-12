# Research: sources/llvm-project/compiler-rt/lib/asan/tests/asan_oob_test.cpp

## Purpose
This gtest file checks heap out-of-bounds detection for scalar reads/writes of different sizes, alignments, and allocation sizes.

## Important APIs/Data Structures
Key helpers are `asan_write_sized_aligned`, `oob_test<T>`, `GetLeftOOBMessage`, `GetRightOOBMessage`, and `OOBTest<T>`. The file uses `malloc_aaa`, `free_aaa`, `asan_write`, `U1`, `U4`, `kLargeMalloc`, and `SANITIZER_WORDSIZE` from test utilities.

## Control Flow
`OOBTest` iterates small allocation sizes, exercises negative offsets, valid offsets, and right-side offsets, then repeats on a large allocation. `OOBRightTest` enumerates access sizes and allocation sizes to check partial-right-overflow reporting. `LargeOOBRightTest` covers allocations just below a large power of two.

## Dependencies
It depends on ASan instrumentation, gtest death tests, sanitizer word-size configuration, and helper allocation functions that avoid unwanted optimization.

## Integration Points
It is included in the instrumented ASan test suite. Strict-alignment targets such as SPARC disable the unaligned integer OOB test through `SKIP_ON_STRICT_ALIGNMENT`.

## Risks
The file notes several tests are extremely slow on Darwin. Right-OOB matching permits `SEGV` on non-Windows for a known issue, so report matching is intentionally loose.

## Test/Build Signals
Passing tests demonstrate consistent left and right heap-buffer-overflow detection, including correct byte-distance report text for small and large allocations.
