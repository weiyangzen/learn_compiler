# Research: sources/linux/tools/testing/selftests/cgroup/test_kill.c

## Purpose
This selftest validates the cgroup v2 `cgroup.kill` interface. It checks killing a populated cgroup, killing a nested hierarchy, and killing a cgroup containing a small fork-bomb workload.

## Important APIs/Data Structures
The main helper is `cg_kill_wait()`, which prepares an inotify wait on `cgroup.events`, writes `1` to `cgroup.kill`, then waits for a modification event. Other helpers are `child_fn()` and `forkbomb_fn()`. The test table is `struct cgkill_test tests[]`.

## Control Flow
`main()` locates cgroup v2 and runs three tests. Each test creates temporary cgroups, starts child processes with `cg_run_nowait()`, waits for population, writes `cgroup.kill`, waits for child exit with pidfd helper `wait_for_pid()`, verifies `populated 0`, and removes cgroups.

## Dependencies
It depends on cgroup v2 `cgroup.kill`, `cgroup.events`, inotify wait helpers, the shared cgroup library, kselftest, and `../pidfd/pidfd.h`.

## Integration Points
The test integrates cgroup event waiting with pidfd-based child cleanup. It overlaps with `cg_killall()` utility behavior but tests the kernel `cgroup.kill` file directly.

## Risks
Process arrays are fixed to expected child counts, and the fork-bomb test can briefly create additional descendants. Cleanup depends on `cgroup.kill` or cgroup destruction being effective.

## Test/Build Signals
The kselftest plan has three cases. Startup skips without cgroup v2. Failures usually mean `cgroup.kill` did not trigger, event notification failed, or `populated` state did not clear.
