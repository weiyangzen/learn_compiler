# Research: sources/linux/tools/testing/selftests/namespaces/regression_pidfd_setns_test.c

## Purpose
This file is a regression suite for active-reference bugs in `setns(pidfd, ...)`. It targets the race where a task exits between namespace-set preparation and commit, leaving namespace active references inconsistent.

## Important APIs/Data Structures
The tests use `create_child()` from `../pidfd/pidfd.h` to obtain a pidfd, `setns(pidfd, flags)` to join multiple namespaces by pidfd, and `write_nointr()`/`read_nointr()` for synchronization. Namespace flags under test include `CLONE_NEWUSER`, `CLONE_NEWUTS`, `CLONE_NEWIPC`, and `CLONE_NEWNET`.

## Control Flow
`simple_pidfd_setns` creates a child without namespace flags, lets it unshare multiple namespaces, waits for a readiness byte, and then calls `setns()` on the pidfd after the child exits. `simple_pidfd_setns_clone` creates the child directly with new namespace flags and calls `setns()` while it sleeps. Both tests ignore `SIGCHLD` for autoreaping and log the `setns()` return value rather than asserting success.

## Dependencies
The file depends on pidfd helper support, kernel pidfd `setns()` semantics, namespace creation permissions, and the kselftest harness. It includes no `listns()` wrapper because the signal being tested is kernel active-reference correctness during pidfd namespace switching.

## Integration Points
This suite complements active-reference and `listns()` tests by covering pidfd-based namespace switching. It is tied to the kernel fix described in the source comment for clean handling of `setns(pidfd, ...)`.

## Risks
Because the tests do not assert `setns()` success, their main value is as a kernel warning/refcount regression trigger under test infrastructure that observes kernel logs or sanitizers. Permission failures during child namespace creation cause child exit failure in the first test path.

## Test/Build Signals
The direct kselftest signal is that the programs complete without assertion failure. The stronger regression signal is absence of kernel active-reference warnings, underflows, or sanitizer reports while executing the pidfd `setns()` paths.
