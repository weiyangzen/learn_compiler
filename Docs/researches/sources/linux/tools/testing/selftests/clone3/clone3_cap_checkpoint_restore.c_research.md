# Research: sources/linux/tools/testing/selftests/clone3/clone3_cap_checkpoint_restore.c

## Purpose
This harness test verifies that `CAP_CHECKPOINT_RESTORE` permits `clone3()` with `set_tid` for a non-root process after dropping uid/gid, while the same operation fails without that capability.

## Important APIs/Data Structures
Key helpers are `child_exit()`, `call_clone3_set_tid()`, `test_clone3_set_tid()`, and `set_capability()`. `struct libcap` is used to reach libcap's underlying capability data and set capability number 40 for `CAP_CHECKPOINT_RESTORE`.

## Control Flow
The test first verifies clone3 support and root uid. It forks a child to obtain a recently freed PID, prepares `set_tid[0]`, sets limited capabilities, enables `PR_SET_KEEPCAPS`, drops to uid/gid 65534, confirms `set_tid` fails with `-EPERM`, restores `CAP_CHECKPOINT_RESTORE`, and confirms `set_tid` succeeds.

## Dependencies
It depends on `kselftest_harness.h`, `clone3_selftests.h`, libcap, `prctl(PR_SET_KEEPCAPS)`, root privileges, and host PID namespace assumptions.

## Integration Points
This test is built by the clone3 Makefile and extends `clone3_set_tid` coverage into capability semantics. It uses the same local clone3 argument structure and syscall wrapper.

## Risks
The code manually sets capability bit 40 through libcap internals, which is sensitive to capability layout expectations. The test assumes a freed PID can be reused and that it runs in the host PID namespace. Non-root execution skips the substantive checks.

## Test/Build Signals
The kselftest harness has one test case. Build requires libcap headers and library. Runtime failures point to capability retention, `CAP_CHECKPOINT_RESTORE`, or clone3 `set_tid` permission regressions.
