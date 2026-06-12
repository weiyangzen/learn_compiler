# Research: sources/linux/tools/perf/util/spark.c

## Purpose

`spark.c` renders a compact sparkline for an array of unsigned long values. It maps values onto `NUM_SPARKS` visual buckets and appends the corresponding UTF-8 tick strings to a caller-provided buffer.

## Important APIs and Data Structures

The single public API is `print_spark(char *bf, int size, unsigned long *val, int numval)`. Internally it uses a static `ticks[NUM_SPARKS]` table and `SPARK_SHIFT` fixed-point scaling to avoid floating-point arithmetic.

## Control Flow

The function first scans the value array to find `min` and `max`. It computes a fixed-point bucket divisor from the range and clamps the divisor to at least one. A second pass converts each value into a bucket index and appends that tick with `scnprintf()`, accumulating the number of bytes printed.

## Dependencies

The implementation depends on `spark.h` for `NUM_SPARKS`, `<limits.h>` for `ULONG_MAX`, and `<linux/kernel.h>` for `scnprintf()`.

## Integration Points

Perf display code can use this helper wherever repeated numeric samples need a small inline trend indicator. The caller owns the destination buffer and decides how many samples are represented.

## Risks

The output strings are multibyte UTF-8 glyphs, so the byte count is not the same as the number of displayed columns. If `numval` is zero, the function computes scaling from the initial `min` and `max` values but emits no ticks. Very large ranges are shifted left by `SPARK_SHIFT`, so overflow behavior should be considered if value ranges approach `ULONG_MAX`.

## Test and Build Signals

Signals include compiling on terminals/builds that accept UTF-8 string literals, checking constant arrays, flat arrays, increasing/decreasing sequences, tiny buffers, and zero-length input. Display tests should verify truncation does not overrun the caller buffer.
