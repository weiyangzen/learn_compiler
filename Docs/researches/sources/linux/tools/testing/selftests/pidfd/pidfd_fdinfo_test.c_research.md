# Research: sources/linux/tools/testing/selftests/pidfd/pidfd_fdinfo_test.c

## Purpose
Tests `/proc/self/fdinfo/<pidfd>` reporting for live, sibling-namespace, and dead pidfd targets.

## Important APIs/Data Structures
Defines `struct error`, `struct child`, `clone_newns()`, `verify_fdinfo()`, `child_fdinfo_nspid_test()`, `test_pidfd_fdinfo_nspid()`, and `test_pidfd_dead_fdinfo()`.

## Control Flow
The test clones children into new PID and mount namespaces with pidfds, remounts procfs inside children, and verifies `NSpid:` lines from parent and sibling namespace perspectives. It then waits for a child to exit and checks dead pidfd fdinfo reports `Pid:` and `NSpid:` as `-1`.

## Dependencies
Depends on clone with `CLONE_PIDFD`, PID and mount namespaces, procfs remounting, `/proc/self/fdinfo`, pidfd helpers, and kselftest TAP helpers.

## Integration Points
Validates the procfs reporting surface for pidfds, including namespace-relative PID visibility.

## Risks
The test uses custom error handling and only has a two-test TAP plan. Namespace or procfs mount failures become fatal or error results. Sibling namespace visibility must remain exactly represented as `0`.

## Test/Build Signals
Passes report two kselftest results: NSpid fdinfo for live namespace cases and fdinfo for a dead process.
