# Research: sources/linux/lib/find_bit_benchmark.c

## Purpose

`find_bit_benchmark.c` is a loadable benchmark module for measuring traversal performance of C bitmap search helpers.

## Important APIs and Data Structures

- `BITMAP_LEN` sets a 327680-bit test size.
- `SPARSE` controls sparse bitmap density.
- Static `bitmap` and `bitmap2` are init-time test inputs.
- Test helpers time `find_first_bit`, `find_first_and_bit`, `find_next_bit`, `find_next_zero_bit`, `find_last_bit`, `find_nth_bit`, and `find_next_and_bit`.
- `find_bit_test()` is the module init routine.

## Control Flow

Module init first fills both bitmaps with random bytes and runs traversal benchmarks for random data. Some first-bit tests use shortened lengths to avoid soft lockups from repeated first-bit clearing. It then clears both bitmaps, sets a sparse random subset of bits, and repeats the benchmark suite. Each helper records time with `ktime_get()` and logs elapsed nanoseconds plus iteration counts. The init function returns `-EINVAL` intentionally so the benchmark can be loaded repeatedly without unloading.

## Dependencies

The file depends on bitmap declarations and operations, random byte and bounded random helpers, ktime, printk, module initialization, and the find-bit API under test.

## Integration Points

It integrates as a test/benchmark module rather than production code. Results appear in kernel logs and compare behavior across bitmap density and helper variants.

## Risks

This is a performance signal, not a full correctness test. Random inputs make run-to-run timings and iteration counts variable. Returning `-EINVAL` is intentional but can look like module load failure to automation. Long loops can still be expensive on slow systems.

## Test and Build Signals

Build requires module support for this benchmark source. Runtime signals are kernel log lines for each helper in random and sparse phases, absence of `WARN_ON()` in nth-bit tests, and the expected final module-init error allowing repeat insertion.
