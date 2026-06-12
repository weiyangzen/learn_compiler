# Research: sources/linux/tools/testing/selftests/pidfd/pidfd_setns_test.c

## Purpose
Exercises `setns()` with pidfds and namespace file descriptors across namespace types, validating one-shot and incremental namespace switching plus invalid flag behavior.

## Important APIs/Data Structures
Defines namespace bit constants and `FIXTURE(current_nsset)` holding preserved namespace fds. Helpers include `switch_timens`, `preserve_ns`, and `in_same_namespace`; tests call `unshare`, `setns`, `pidfd_open`, `fork`, and namespace comparison via `/proc/<pid>/ns/*`.

## Control Flow
Setup preserves the caller namespaces, creates or skips namespace types according to privilege/support, and prepares a child namespace set. Tests then attempt invalid flags, exited pidfd use, incremental pidfd `setns`, namespace-fd `setns`, pidfd-derived namespace fds, one-shot setns, and a no-foul-play restoration check.

## Dependencies
Depends on Linux namespace syscalls, pidfd wrappers, kselftest harness, `/proc` namespace symlinks, privileges for user/mount/net/time namespace operations, and signal/wait synchronization.

## Integration Points
Integrates pidfd support with the generic `setns` ABI and validates that namespace switching from pidfds behaves consistently with direct namespace fds.

## Risks
Namespace tests are environment-sensitive: privileges, LSM policy, disabled namespace types, or time namespace support can cause skips or different errors. Failure to restore namespaces can affect the running test process.

## Test/Build Signals
Passing output is harness success or explicit skip for unsupported namespaces. Runtime failures identify incorrect `EINVAL`, namespace mismatch after switching, or inability to restore original namespace state.
