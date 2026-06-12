# Research: sources/linux/tools/perf/bench/find-bit-bench.c

## Purpose
This file benchmarks bitmap iteration using `for_each_set_bit` against a linear `test_bit` loop over varying bitmap sizes and densities.

## Important APIs/Data Structures
- `bench_mem_find_bit()` is the entry point.
- `do_for_each_set_bit(unsigned int num_bits)` constructs bitmaps, runs both approaches, and prints timing stats.
- `workload()` creates observable side effects through `accumulator` and `use_of_val`.
- `asm_test_bit()` uses the x86 `bt` instruction on i386/x86_64; other architectures use `test_bit`.

## Control Flow
The entry point parses outer and inner iteration counts, then tests bitmap sizes from 1 to 2048 bits. For each size, the helper varies set-bit counts by powers of two, initializes a bitmap with evenly spaced set bits, times repeated `for_each_set_bit` traversal, validates accumulator increments in debug builds, then times a full bit-index loop using `asm_test_bit`/`test_bit`. It reports average and standard deviation for both methods.

## Dependencies
The benchmark depends on Linux bitmap/bitops helpers, perf stats utilities, parse-options, time constants, and `bench.h`. The x86 inline assembly path depends on x86 build targets.

## Integration Points
The entry point is declared as `bench_mem_find_bit` in `bench.h` and is part of the perf bench memory group.

## Risks
Stats objects are initialized once per bitmap size and then updated across density steps, so reported averages include prior density measurements rather than being reset per density. The inline assembly path intentionally diverges from generic `test_bit` behavior only in implementation, not semantics. The workload side effects prevent optimization but add small fixed overhead.

## Test/Build Signals
Build signals include successful compilation on x86 and non-x86 paths. Runtime signals include output for each bitmap size/density combination and debug assertions passing for accumulator counts.
