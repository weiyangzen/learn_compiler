# Research: sources/linux/tools/testing/selftests/pidfd/pidfd_autoreap_test.c

## Purpose
Tests proposed or new clone3 flags around automatic child reaping, no-new-privs, and pidfd-triggered autokill.

## Important APIs/Data Structures
Defines fallback `CLONE_AUTOREAP`, `CLONE_NNP`, and `CLONE_PIDFD_AUTOKILL`, capability structs for `capset`, `drop_all_caps()`, `create_autoreap_child()`, `create_autokill_child()`, and many kselftest cases covering flag validation and behavior. Uses `struct pidfd_info` with `PIDFD_INFO_EXIT`.

## Control Flow
Tests create children with different clone3 flag combinations, poll pidfds for exit, query `PIDFD_GET_INFO`, verify `waitpid()` reports `ECHILD` for autoreaped children, and exercise signal exits, reparenting, multithreaded process exit, non-inheritance to grandchildren, `CLONE_NNP`, and autokill on closing the clone-created pidfd.

## Dependencies
Depends on `clone3()`, pidfds, `PIDFD_GET_INFO`, `poll()`, `pidfd_send_signal`, pthreads, socketpairs, subreaper prctl, no-new-privs prctl, capabilities, and kselftest harness macros.

## Integration Points
Extends pidfd selftests into process-lifecycle semantics where pidfds can observe or control children without zombies.

## Risks
These flags may not be supported on many kernels; tests skip on `EINVAL` for unsupported feature probes. Capability-dropping tests affect the current test process. Timing windows use sleeps and polling.

## Test/Build Signals
Expected unsupported-kernel signal is a kselftest skip for `CLONE_AUTOREAP`, `CLONE_NNP`, or `CLONE_PIDFD_AUTOKILL`. Passes verify exit code encoding, signal encoding, no zombies, and required `EINVAL` or `EPERM` validation.
