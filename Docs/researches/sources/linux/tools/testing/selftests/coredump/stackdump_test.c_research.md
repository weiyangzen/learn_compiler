# Research: sources/linux/tools/testing/selftests/coredump/stackdump_test.c

## Purpose
Verifies that a pipe-style core_pattern helper can inspect every thread of a crashing process and observe nonzero stack pointers.

## Important APIs/Data Structures
Uses the shared coredump fixture, crashing_child(), NUM_THREAD_SPAWN, readlink(/proc/self/exe), dirname(), direct core_pattern writes, waitpid(), getline(), and strtoull().

## Control Flow
The test builds a core_pattern command pointing at stackdump, forks a multithreaded crashing child, waits for the core event, polls for stack_values, and checks every recorded stack value is nonzero and the count equals 1 + NUM_THREAD_SPAWN.

## Dependencies
Requires writable /proc/sys/kernel/core_pattern, procfs access to task stat files, stackdump next to the test binary, and coredump generation enabled for the crash.

## Integration Points
Combines the stackdump shell helper with the coredump shared fixture and validates coredump helper execution rather than socket coredump transport.

## Risks
Global core_pattern changes and timing of helper file creation are the main risks; the test allows up to 10 seconds of polling inside a 120 second kselftest timeout.

## Test/Build Signals
Pass requires WCOREDUMP on the child and exactly 129 nonzero stack entries in stack_values.
