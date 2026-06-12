# Research: sources/linux/arch/arm64/lib/strnlen.S

## Purpose
This file implements ARM64 `strnlen`, computing the length of a string but stopping at a maximum bound.

## Important APIs/Data Structures
The exported API is `strnlen`, via `__pi_strnlen`. The implementation uses the same repeated-byte zero-detection technique as `strlen`, with added tracking for the maximum byte count expressed in aligned-word units.

## Control Flow
The routine first handles the bounded-length arithmetic, including careful treatment when the limit is near `ULONG_MAX`. It then aligns and masks initial data, scans through words for NUL bytes, and returns either the first NUL position or the provided limit via the `.Lhit_limit` path.

## Dependencies
It depends on assembler support and is built through [`sources/linux/arch/arm64/lib/Makefile`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm64/lib/Makefile).

## Integration Points
This file pairs naturally with `strlen.S` and `strncmp.S`, supplying the bounded-length primitive for in-kernel string handling.

## Risks
The tricky part is limit arithmetic around alignment and overflow avoidance. A miscalculation there would return lengths past the limit or fault on a nominally bounded call.

## Test/Build Signals
Signals are correct results for limits smaller than the actual string, equal to the string length, larger than the string length, and very large near-overflow bounds.
