# Research: sources/linux/tools/perf/arch/arm/include/arch-tests.h

## Purpose
Declares the ARM architecture-specific perf test suite list.

## Important APIs/Data Structures
- `extern struct test_suite *arch_tests[];` exposes the null-terminated architecture test array.

## Control Flow
No runtime flow exists in the header; test registration code defines the array and generic test code consumes it.

## Dependencies
Requires `struct test_suite` to be known by includers or treated as an incomplete type.

## Integration Points
Included by ARM test implementation files and generic perf test discovery.

## Risks
The declaration must match the definition in `arch/arm/tests/arch-tests.c`; otherwise linking or test enumeration fails.

## Test/Build Signals
ARM perf test builds should link with `arch_tests` and enumerate DWARF unwind and vectors-page tests where configured.
