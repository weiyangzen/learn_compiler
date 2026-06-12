# Research: sources/linux/tools/testing/selftests/pid_namespace/regression_enomem.c

## Purpose
Regression test for PID reservation failure reporting after the init process of a PID namespace exits.

## Important APIs/Data Structures
Contains a single `TEST(regression_enomem)` using `unshare(CLONE_NEWUSER)` when non-root, `unshare(CLONE_NEWPID)`, `fork()`, and `wait_for_pid()`.

## Control Flow
The test enters a new PID namespace, forks the namespace init child and waits for it to exit, then attempts a second fork. Once namespace init has exited, the second fork must fail with `errno == ENOMEM`.

## Dependencies
Depends on PID namespaces, optional user namespaces for non-root, fork/wait behavior, and pidfd helper wait wrappers.

## Integration Points
Targets kernel regressions in PID namespace lifecycle and fork error propagation.

## Risks
If unprivileged user namespaces are disabled, non-root setup may fail. The test relies on specific Linux semantics where forking after PID namespace init exits reports `ENOMEM`.

## Test/Build Signals
Passes when the first child exits successfully and the second `fork()` returns negative with `ENOMEM`. Any different errno or successful fork fails the kselftest.
