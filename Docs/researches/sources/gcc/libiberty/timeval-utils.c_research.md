# Research: sources/gcc/libiberty/timeval-utils.c

## Purpose
Implements two basic `struct timeval` arithmetic helpers so callers can add and subtract time intervals portably without repeating normalization logic.

## Important APIs/Data Structures
Public APIs: `timeval_add` and `timeval_sub`. The only important data structure is the standard `struct timeval`.

## Control Flow
`timeval_add` adds seconds and microseconds separately, then normalizes any carry when `tv_usec >= 1000000`. `timeval_sub` subtracts the fields separately and normalizes borrow when `tv_usec < 0` by decrementing seconds and adding one million microseconds.

## Dependencies
Includes `config.h`, time-related system headers via the usual `TIME_WITH_SYS_TIME` portability logic, and `timeval-utils.h`.

## Integration Points
This file is a small shared arithmetic layer for timing and profiling code elsewhere in libiberty and GCC.

## Risks
The helpers assume both inputs are already normalized `timeval` values. There is no overflow detection for very large `tv_sec` sums or differences.

## Test/Build Signals
No tests are included in the listed files. The function contracts are documented directly in the source comments.
