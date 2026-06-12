# Research: sources/linux/tools/testing/selftests/clone3/clone3_set_tid.c

## Purpose
This selftest validates `clone3()` `set_tid` behavior across invalid inputs, PID reuse, new PID namespaces, nested namespace PID assignment, and failure-path cleanup.

## Important APIs/Data Structures
It defines `MAX_PID_NS_LEVEL`, two synchronization pipes, `child_exit()`, `call_clone3_set_tid()`, and `test_clone3_set_tid()`. The main data array is `pid_t set_tid[MAX_PID_NS_LEVEL * 2]`, reused for many size and PID-value combinations.

## Control Flow
`main()` sets a 29-test plan, verifies clone3 support, reads `/proc/sys/kernel/pid_max`, and runs invalid-size/value tests. Root-only sections test duplicate PID handling, PID reuse after a child exits, `CLONE_NEWPID`, nested PID namespace setup with `unshare()`, synchronized child lifetime through pipes, and `/proc/$pid/status` `NSpid` verification.

## Dependencies
It depends on clone3 support, root privileges for most `set_tid` namespace operations, `/proc/sys/kernel/pid_max`, `/proc/$pid/status`, pipes, fork/unshare/wait APIs, and `clone3_selftests.h`.

## Integration Points
This is the primary `set_tid` clone3 ABI test and is complemented by the capability-specific checkpoint/restore test.

## Risks
The test assumes host PID namespace for several expectations and manually adjusts kselftest counters after nested child execution. PID reuse and namespace state are inherently sensitive to environment and privilege. Non-root execution marks remaining root-only tests skipped.

## Test/Build Signals
The planned 29 results cover invalid inputs, namespace behavior, and expected `NSpid` values. Failures indicate incorrect errno handling, PID allocation leaks, namespace PID mapping errors, or permission regressions.
