# Research: sources/linux/tools/testing/selftests/powerpc/mm/segv_errors.c

## Purpose
Checks that SIGSEGV fault details and user context are reported correctly for memory errors.

## Important APIs/Data Structures
Defines `segv_handler()`, `test_segv_errors()`, and `main()`. Uses `ucontext_t`, assertions, and mmap-based fault setup.

## Control Flow
The test installs a SIGSEGV handler, triggers controlled memory faults, examines signal code/context fields, recovers or exits according to expected behavior, and reports through the harness.

## Dependencies
Uses signal, mmap, ucontext, assert, standard C headers, and `utils.h`.

## Integration Points
Provides baseline segmentation-fault metadata coverage for the PowerPC mm selftests.

## Risks
Signal metadata is ABI-sensitive. Handler recovery must avoid re-executing the same fault indefinitely, and expectations may differ across kernel revisions or fault types.

## Test/Build Signals
Runtime pass means controlled segfaults delivered expected `siginfo`/context data and the test recovered correctly.
