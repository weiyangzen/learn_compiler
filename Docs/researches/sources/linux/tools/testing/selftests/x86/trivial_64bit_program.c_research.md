# Research: sources/linux/tools/testing/selftests/x86/trivial_64bit_program.c

## Purpose
Provides a minimal 64-bit executable used as a build/run smoke target for x86 selftest infrastructure.

## Important APIs/Data Structures
Contains `main()` with only standard I/O dependency.

## Control Flow
Runs a trivial body and exits normally.

## Dependencies
Requires the native 64-bit C compiler and libc headers.

## Integration Points
Acts as a baseline that the selftest build and execution environment can run x86-64 programs.

## Risks
Low behavioral risk; failures point to build environment or harness setup problems.

## Test/Build Signals
Compile success and zero exit status indicate the smoke check passed.
