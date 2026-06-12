# Research: sources/linux/tools/perf/tests/bitmap.c

## Purpose
This test verifies that CPU maps converted into Linux bitmaps print back to the expected compact range strings.

## Important APIs and Data Structures
`get_bitmap` uses `perf_cpu_map__new`, `bitmap_zalloc`, `perf_cpu_map__for_each_cpu`, and `__set_bit`. `test_bitmap` formats with `bitmap_scnprintf` and compares with the input string.

## Control flow
`test__bitmap_print` runs a fixed set of CPU-list strings through `test_bitmap`. Each case parses the string, sets bits, prints the bitmap, and asserts exact string equality.

## Dependencies
It depends on perf cpumap APIs, Linux bitmap helpers, perf test macros, and debug logging.

## Integration points
`DEFINE_SUITE("Print bitmap", bitmap_print)` registers it for the perf test harness and it appears in the generic tests list.

## Risks
The expected strings assume canonical formatting preserves these exact forms. `NBITS` is fixed at 100, so cases must stay below that range.

## Test and Build Signals
Runtime signal is `perf test "Print bitmap"` returning `Ok`.
