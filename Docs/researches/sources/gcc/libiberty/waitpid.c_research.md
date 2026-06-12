# Research: sources/gcc/libiberty/waitpid.c

## Purpose
Emulates `waitpid` on systems that only expose `wait`, providing just enough compatibility for libiberty callers.

## Important APIs/Data Structures
Sole API: `pid_t waitpid (pid_t pid, int *stat_loc, int options)`. `options` is explicitly unused in this implementation.

## Control Flow
The function loops forever calling `wait(stat_loc)` until either the returned PID matches the requested `pid` or `wait` itself returns `-1`. On MinGW it remaps `wait` to `_cwait` with `_WAIT_CHILD`.

## Dependencies
Includes `config.h`, `ansidecl.h`, `sys/types.h`, optional `sys/wait.h`, and on MinGW `process.h`.

## Integration Points
This wrapper fills a missing process-control API for portability code such as execution helpers and tests.

## Risks
Only the exact-PID case is modeled; `options` are ignored, so callers expecting `WNOHANG` or process-group semantics will be disappointed. Reaping unrelated children while looping can also change observable behavior relative to a real `waitpid`.

## Test/Build Signals
There is no direct testsuite file for this wrapper in the listed set, but `test-pexecute.c` exercises child-process status handling and would indirectly depend on correct wait behavior on some hosts.
