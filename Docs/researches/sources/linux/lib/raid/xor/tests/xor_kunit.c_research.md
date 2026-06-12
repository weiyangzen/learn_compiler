# Research: sources/linux/lib/raid/xor/tests/xor_kunit.c

## Purpose

Tests `xor_gen()` against a simple byte-wise reference implementation over randomized buffers, lengths, alignments, and source counts.

## Important APIs and Data Structures

- Defines constants for seed, max bytes, max buffers, and iteration count.
- Uses global `test_buffers`, `test_dest`, `test_ref`, and `rng`.
- Main test case is `xor_test`; suite setup/teardown allocate and free vmalloc buffers.

## Control Flow

- Suite init allocates page-rounded buffers, seeds deterministic random data, and fills destination/reference/source buffers.
- Each iteration chooses 1-64 source buffers, a 512-byte-multiple length, optional randomized 64-byte alignment or end-of-buffer placement, runs reference XOR then `xor_gen()`, and compares memory.
- Guard-page placement helps catch assembly overreads.

## Dependencies

- Depends on KUnit, prandom, string choice helpers, vmalloc, and `<linux/raid/xor.h>`.
- Exercises whichever XOR template the core selected for the running kernel.

## Integration Points

- Provides cross-backend functional coverage for generic, assembly, and SIMD XOR implementations.
- Complements boot-time XOR benchmarking by verifying correctness rather than throughput.

## Risks

- The deterministic seed gives repeatability but may miss rare alignment/source-count combinations.
- The test assumes the public API alignment and length contract while deliberately varying valid offsets.

## Test and Build Signals

- Build signal is successful compilation under `CONFIG_XOR_KUNIT_TEST`.
- Runtime signal is all 1000 randomized iterations passing without memory mismatches or guard-page faults.
