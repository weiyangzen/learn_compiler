# Research: sources/linux/tools/testing/selftests/x86/test_FCMOV.c

## Purpose
Tests x87 FCMOV instruction behavior and signal safety by executing floating-point conditional moves under timed signal interruption.

## Important APIs/Data Structures
Uses the `TEST` macro to generate FCMOV cases, `sighandler()`, and `main()` to iterate instruction variants and compare floating-point results.

## Control Flow
`main()` installs a signal handler, sets up periodic interruption, executes generated FCMOV assembly tests, and validates that each condition selects the expected floating-point operand.

## Dependencies
Depends on x87 FPU instructions, GNU inline assembly, signals/timers, and standard C result checking.

## Integration Points
Part of x86 instruction selftests covering FPU state preservation across kernel signal delivery.

## Risks
CPU/FPU feature availability, compiler floating-point options, and asynchronous signal timing can affect reproducibility.

## Test/Build Signals
Passing means all generated FCMOV cases produce expected values despite signal activity; build requires assembler support for FCMOV mnemonics.
