# Research: sources/linux/tools/perf/util/spark.h

## Purpose

`spark.h` declares the tiny sparkline rendering interface used by perf utility code.

## Important APIs and Data Structures

It defines `NUM_SPARKS` as the number of visual levels and declares `print_spark(char *bf, int size, unsigned long *val, int numval)`.

## Control Flow

There is no runtime logic in the header. Include-time use gives callers the level count and the renderer prototype implemented in `spark.c`.

## Dependencies

The header is self-contained and does not include other headers. Callers must provide appropriate declarations for standard integer and buffer types through their own include graph.

## Integration Points

Any perf display path can include this header to generate a compact trend string from sampled values. The API keeps allocation outside the helper by requiring a caller-supplied buffer.

## Risks

Changing `NUM_SPARKS` requires updating the tick table in `spark.c`. The function takes a mutable `unsigned long *` even though it only reads values, so const-correctness is not enforced by the interface.

## Test and Build Signals

Build signals include direct inclusion from C files and matching the implementation prototype. Runtime signals are covered by `print_spark()` tests for bucket mapping, buffer truncation, and edge ranges.
