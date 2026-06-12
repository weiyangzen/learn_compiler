# Research: sources/linux/tools/testing/selftests/rlimits/rlimits-per-userns.c

## Purpose
This selftest checks that `RLIMIT_NPROC` behavior remains correct when processes change credentials and unshare user namespaces. It creates two service children under a low process limit and expects them to remain killable by `SIGUSR1`, demonstrating the tested namespace/resource-limit path did not fail unexpectedly.

## Important APIs/Data Structures
The main helpers are `setrlimit_nproc()` and `fork_child()`. `setrlimit_nproc()` sets both soft and hard `RLIMIT_NPROC` to the requested value. `fork_child()` forks, sets `PR_SET_PDEATHSIG`, resets `SIGUSR1`, switches to uid/gid `60000`, unshares `CLONE_NEWUSER`, and re-execs the current program with `I_AM_SERVICE=1`. Arrays `child[NR_CHILDS]` and `wstatus[NR_CHILDS]` track child PIDs and wait statuses.

## Control Flow
If `I_AM_SERVICE` is present, the process pauses indefinitely until signaled. Otherwise `main()` sets `RLIMIT_NPROC` to 1, forks two children with a small delay, polls them with `waitpid(..., WNOHANG)`, and periodically sends `SIGUSR1` to active children. The final validation expects each child to have been terminated by `SIGUSR1`; any normal exit or other signal is treated as failure.

## Dependencies
The test uses Linux resource limits, `prctl`, credentials, `unshare(CLONE_NEWUSER)`, signals, `execve`, and wait APIs. It assumes the executing environment permits the uid/gid transition and user namespace creation used by the test.

## Integration Points
It is built by the local rlimits Makefile as `rlimits-per-userns`. The self-reexec pattern uses `argv[0]` as `service_prog`, so the built binary path is part of the runtime contract.

## Risks
The test is sensitive to privilege, uid/gid availability, user namespace policy, and process limits in the surrounding environment. Running as root is explicitly considered by the comment because root can exceed this rlimit. The polling loop assumes children are eventually observable and signalable.

## Test/Build Signals
The program logs progress with `warnx()`. It exits success only after both children are killed by `SIGUSR1` and prints `Test passed`; otherwise it exits failure through `err()` or explicit failure checks.
