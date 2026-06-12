# Research: sources/linux/tools/testing/selftests/x86/test_FCOMI.c

## Purpose
Verifies x87 FCOMI/FCOMIP and unordered comparison variants, including NaN cases and signal-interrupted FPU state preservation.

## Important APIs/Data Structures
Defines comparison helpers `test()`, `test_qnan()`, `testu_qnan()`, `testu_snan()`, `testp()`, `testp_qnan()`, `testup_qnan()`, `sighandler()`, and `main()`.

## Control Flow
The program installs a handler, runs ordered and unordered x87 comparison instructions against normal, quiet-NaN, and signaling-NaN operands, and checks resulting condition flags and exceptions against expected values.

## Dependencies
Uses x87 assembly, signal/timer APIs, floating-point exception behavior, and C comparison/reporting logic.

## Integration Points
Exercises CPU FPU instruction semantics and kernel preservation of FPU state across signals.

## Risks
NaN exception semantics and FPU control word state must be stable; compiler optimizations around floating-point values can disturb expected assembly inputs.

## Test/Build Signals
A successful run reports all FCOMI variants passing; build needs GNU C and x87 instruction assembler support.
