# Research: sources/linux/tools/testing/selftests/cgroup/test_pids.c

## Purpose
This selftest validates the cgroup v2 pids controller. It checks that `pids.max` prevents forking above the configured limit and that `pids.events` are accounted at the cgroup that owns the limit when local events are supported.

## Important APIs/Data Structures
Helpers `run_success()` and `run_pause()` provide child workloads. Tests are stored in `struct pids_test tests[]`, covering `test_pids_max()` and `test_pids_events()`.

## Control Flow
`main()` locates cgroup v2, verifies `pids` appears in `cgroup.controllers`, enables `+pids`, and runs two tests. The tests create cgroups, set `pids.max`, move the current task or a child into the hierarchy, attempt an extra fork through `cg_run_nowait()`, expect `EAGAIN`, and validate event counters.

## Dependencies
It depends on cgroup v2 pids controller files, `cgroup_feature("pids_localevents")` for the events test, signals for cleanup, and `cgroup_util.c`.

## Integration Points
This is a small controller-specific cgroup selftest integrated through the common kselftest and cgroup utility layers.

## Risks
The test temporarily moves the current process into the test cgroup and must move it back to root during cleanup. Incorrect pids limits could prevent helper creation and complicate cleanup. Event semantics depend on the `pids_localevents` feature.

## Test/Build Signals
The plan has two cases. Startup skips without cgroup v2 or pids controller; `test_pids_events` skips without `pids_localevents`. Failures indicate missing fork denial or incorrect `pids.events` attribution.
