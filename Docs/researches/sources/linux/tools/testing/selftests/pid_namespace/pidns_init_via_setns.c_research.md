# Research: sources/linux/tools/testing/selftests/pid_namespace/pidns_init_via_setns.c

## Purpose
Tests that a process can become PID 1 in a newly created PID namespace by joining `pid_for_children` via `setns()`, including a clone3 `set_tid` variant.

## Important APIs/Data Structures
Uses tests `pidns_init_via_setns` and `pidns_init_via_setns_set_tid`, global `set_tid[] = {1, 1001}`, and helper functions for child, wrapper, and grandchild validation. Uses `struct __clone_args` with `set_tid` and `set_tid_size`.

## Control Flow
The first test forks a child, the parent unshares `CLONE_NEWPID`, the child opens the parent's `/proc/<pid>/ns/pid_for_children`, joins it with `setns()`, forks a grandchild, and the grandchild checks `getpid() == 1`. The second test starts in a new PID namespace, creates an inner PID namespace owned by a new user namespace, then uses `clone3()` with `set_tid` and validates the trailing `NSpid` values from `/proc/self/status`.

## Dependencies
Depends on PID and user namespaces, procfs namespace handles, `setns()`, `clone3()`, `set_tid` support, pipe synchronization, and pidfd helper wrappers.

## Integration Points
Exercises PID namespace creation/join semantics used by container runtimes and namespace management tools.

## Risks
The `set_tid` variant requires root and skips otherwise. User namespace availability affects non-root behavior in the first test. Procfs must expose `pid_for_children` and `NSpid`.

## Test/Build Signals
Kselftest passes when child and grandchild waits return 0. The root-only variant skips with `This test needs root to run!`.
