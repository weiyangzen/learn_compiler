# Research: sources/linux/tools/testing/selftests/pidfd/pidfd_wait.c

## Purpose
Tests waiting on pidfds through `waitid(P_PIDFD, ...)`, including simple exit status, stopped/continued/killed states, and nonblocking pidfds.

## Important APIs/Data Structures
Uses `TEST` harness cases `wait_simple`, `wait_states`, and `wait_nonblock`. Important calls include `clone3`/pidfd creation via `pidfd.h`, `waitid`, `kill`, `waitpid`, `fcntl` nonblocking behavior, and `siginfo_t` validation.

## Control Flow
Each test creates a child with an associated pidfd, drives it through exit or signal states, and verifies `waitid` reports the expected `si_code`, status, and error behavior. Nonblocking coverage checks `EAGAIN` before final child exit.

## Dependencies
Depends on Linux pidfd wait support, `linux/sched.h`, kselftest harness, signals, resource/time headers, and process wait semantics.

## Integration Points
Integrates pidfds with the standard wait API, validating that pidfds can be used as wait targets rather than only as signaling or polling handles.

## Risks
State sequencing is sensitive to signal timing and whether child state changes are consumed by earlier waits. Nonblocking behavior depends on correctly setting fd flags on the pidfd.

## Test/Build Signals
Harness pass/fail output is the primary signal. Unsupported syscall paths are skipped or expected-failed through the local `SKIP` macro alias, while mismatched `siginfo_t` fields produce assertion failures.
