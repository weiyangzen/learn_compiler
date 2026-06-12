# Research: sources/linux/tools/testing/selftests/x86/test_FISTTP.c

## Purpose
Tests x87 FISTTP truncating integer-store instructions for multiple operand sizes while signals may interrupt execution.

## Important APIs/Data Structures
Defines `test()` for instruction/value checks, `sighandler()`, and `main()` for setup and iteration.

## Control Flow
`main()` installs signal interruption, executes FISTTP assembly conversions from floating-point values to integers, and validates truncation results for supported destination widths.

## Dependencies
Uses x87/SSE3-era FISTTP instruction support, GNU assembly, POSIX signals, and timer/select headers.

## Integration Points
Covers FPU instruction behavior and kernel FPU context handling under signal delivery.

## Risks
Older CPUs or emulators may not support FISTTP; rounding/control-word assumptions and compiler FPU mode can skew results.

## Test/Build Signals
Passing means all tested FISTTP conversions match expected truncated integers; build requires assembler support for the instruction.
