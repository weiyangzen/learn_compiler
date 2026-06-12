# Research: sources/linux/tools/testing/selftests/cgroup/test_cpuset.c

## Purpose
This cgroup v2 cpuset test validates permission checks for process migration and delegated subtree controller changes. It focuses on whether unprivileged operations are authorized based on parent cgroup files and delegated control-file ownership.

## Important APIs/Data Structures
The test table uses `struct cpuset_test`. Helpers include `idle_process_fn()`, `do_migration_fn()`, `do_controller_fn()`, and `test_cpuset_perms_object()`. It relies on `TEST_UID` to drop worker privileges to an unprivileged uid.

## Control Flow
`main()` finds the cgroup v2 root, enables `+cpuset`, and runs three tests. `test_cpuset_perms_object_allow()` and `_deny()` create sibling cgroups, chown selected `cgroup.procs` files, start a privileged idle process, then run an unprivileged migration attempt and compare success to the expected allow/deny state. `test_cpuset_perms_subtree()` chowns parent and child controls and verifies an unprivileged child can enable and disable `+cpuset`.

## Dependencies
The test depends on cgroup v2 cpuset support, root privileges for `chown()` and setup, the shared cgroup utility library, and `kselftest.h`. It intentionally avoids setting child `cpuset.cpus` in object migration tests.

## Integration Points
It complements the shell cpuset tests by covering v2 permission behavior in C. It uses `cg_run()` to isolate privilege-dropping workers while keeping the parent privileged for cleanup.

## Risks
Permission semantics are sensitive to cgroup delegation rules and file ownership. The cleanup path must kill spawned idle workers before removing cgroups. Enabling cpuset at the root can fail if the environment has conflicting cpuset state.

## Test/Build Signals
The kselftest plan has three cases. Startup skips when cgroup v2 is absent or `+cpuset` cannot be enabled. Failures identify permission regressions in migration or subtree-control delegation.
