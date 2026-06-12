# Research: sources/linux/tools/testing/selftests/timens/vfork_exec.c

## Purpose
Checks time namespace inheritance through vfork/exec and validates visibility in an additional thread.

## Important APIs/Data Structures
Defines `OFFSET`, `thread_args`, `tcheck`, `check_in_thread`, and `check`; uses pthreads, vfork/exec-style process flow, `_gettime`, and namespace helpers.

## Control Flow
Main records baseline monotonic time, sets a namespace offset, then verifies expected time in process and thread contexts before and after exec-style transitions.

## Dependencies
Depends on `timens.h`, `log.h`, pthreads, process creation, and the test binary being executable from the expected working directory.

## Integration Points
Complements `exec.c` by covering vfork-like semantics and thread observations for namespace time.

## Risks
The process/thread timing tolerance is small enough that severe scheduling stalls can look like failures. Self-exec naming assumptions are similar to `exec.c`.

## Test/Build Signals
Build through timens Makefile. Runtime emits a one-item kselftest plan and exits according to child/thread checks.
