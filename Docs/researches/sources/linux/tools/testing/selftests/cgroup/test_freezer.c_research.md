# Research: sources/linux/tools/testing/selftests/cgroup/test_freezer.c

## Purpose
This C selftest validates cgroup v2 freezer behavior. It covers freezing and unfreezing populated trees, fork-heavy cgroups, creation/removal under frozen parents, task migration between frozen/running cgroups, ptrace/stopped/vfork interactions, and `frozen_usec` time accounting.

## Important APIs/Data Structures
Important helpers include `cg_check_frozen()`, `cg_freeze_nowait()`, `cg_freeze_wait()`, `cg_enter_and_wait_for_frozen()`, `child_fn()`, `forkbomb_fn()`, `vfork_fn()`, and `cg_check_freezetime()`. The test table is `struct cgfreezer_test tests[]`.

## Control Flow
`main()` discovers cgroup v2 and runs 17 tests. Each test creates a temporary cgroup or hierarchy, starts child workloads through `cg_run_nowait()`, writes `cgroup.freeze`, waits for inotify events through `cg_prepare_for_wait()`/`cg_wait_for()`, validates `cgroup.events` or `cgroup.stat.local`, and destroys the hierarchy.

## Dependencies
It depends on cgroup v2 freezer files, inotify wait helpers from `cgroup_util.c`, ptrace support, signals, `vfork()`, `/proc/$pid/stat`, and kselftest reporting.

## Integration Points
The file integrates with the shared cgroup library and with wait helper implementations declared in `cgroup_util.h`. It is a controller-specific cgroup selftest binary.

## Risks
Some tests intentionally create many sleeping or forked processes and rely on cleanup via `cg_destroy()`/`cg_killall()`. Time accounting tests use microsecond sleeps and can be sensitive to very slow or overloaded systems. Ptrace tests depend on process states that can vary with security policy.

## Test/Build Signals
The kselftest plan has 17 cases. Skips occur when v2 or freeze-time accounting is unavailable. Failures identify broken frozen state propagation, missing events, task-state corner cases, or incorrect `frozen_usec` accounting.
