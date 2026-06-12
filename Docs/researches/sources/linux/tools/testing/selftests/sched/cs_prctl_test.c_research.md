# Research: sources/linux/tools/testing/selftests/sched/cs_prctl_test.c

## Purpose
Tests core scheduling cookie creation, sharing, and querying through `prctl(PR_SCHED_CORE, ...)` across processes, threads, and process groups.

## Important APIs/Data Structures
`enum pid_type` mirrors PID/TGID/PGID target types. `struct child_args` stores child process pid, pipe fds, and thread tids. Helpers include `_prctl()`, `get_cs_cookie()`, `create_threads()`, `create_processes()`, `disp_processes()`, and `validate()`.

## Control Flow
Main parses process/thread/delay options, places itself in a new process group, creates child processes and clone threads, validates initial zero cookie, creates a PGID cookie, creates a distinct TGID cookie for a random child, shares cookies to and from PID targets, shares to the PGID, tests invalid commands/arguments, reports validation count, sleeps or waits for keypress, and kills children.

## Dependencies
Depends on clone, process groups, pipes, `prctl(PR_SCHED_CORE)`, `getpgid`, signal cleanup, pthread-like clone flags, and glibc or syscall fallback for `gettid`.

## Integration Points
Integrated as the only sched collection test built by the local makefile. It probes kernel core scheduling support directly.

## Risks
Uses one static process stack for all child process clones, which is fragile if children run concurrently during setup. The test creates long-lived tasks and must clean them on errors. Unsupported core scheduling triggers failure handling rather than a formal kselftest skip.

## Test/Build Signals
Success prints `SUCCESS !!!` and exits zero. Validation failures exit with code 10; setup errors exit failure.
