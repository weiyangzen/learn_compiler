# Research: sources/linux/tools/power/cpupower/utils/helpers/bitmask.c

## Purpose
This file provides a small embedded CPU bitmask library for cpupower. It allocates masks, sets/clears/tests bits, parses CPU list syntax, and formats masks back into compact ranges.

## Important APIs/Data Structures
The implementation operates on `struct bitmask` from `bitmask.h`, whose `maskp` is an unsigned-long array. Public APIs include `bitmask_alloc`, `bitmask_free`, `bitmask_setbit`, `bitmask_setall`, `bitmask_clearall`, `bitmask_isallclear`, `bitmask_isbitset`, `bitmask_first`, `bitmask_next`, `bitmask_last`, `bitmask_parselist`, and `bitmask_displaylist`.

## Control Flow
Allocation computes the number of longs needed for `n` bits and zeroes the storage. Primitive bit access is isolated in `_getbit` and `_setbit`. Parsing splits on commas, supports ranges and optional strides (`a-b:s`), validates delimiters through `scan_was_ok`, rejects out-of-range endpoints, and clears the mask on error. Display walks consecutive set-bit ranges and appends either single values or `a-b` spans to the caller buffer.

## Dependencies
It uses libc allocation, string, and `sscanf`/`snprintf`. It has no Linux-specific dependency, but comments note compatibility with kernel affinity bitmask layout.

## Integration Points
`cpupower.c` uses this library to parse global `--cpu` masks. Most command modules use it to decide which CPUs to inspect or modify. `misc.c` uses `bitmask_displaylist` for online/offline reports.

## Risks
`bitmask_parselist` does not reject a zero stride, which can create an infinite loop for input like `0-3:0`. Allocation failures are returned as null, but callers often do not check. `bitmask_free` writes a tripwire to the freed object before freeing it, which helps catch double frees only under memory debugging.

## Test/Build Signals
Unit tests should cover single CPUs, ranges, strides, comma lists, invalid delimiters, descending ranges, out-of-range CPUs, zero stride, empty masks, and display truncation behavior. Command-level smoke tests include `cpupower -c 0,2-4:2 info` and invalid `-c` lists.
