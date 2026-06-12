# Research: sources/linux/tools/testing/selftests/mqueue/mq_open_tests.c

## Purpose
`mq_open_tests.c` validates POSIX message queue creation limits and default attribute behavior under different `/proc/sys/fs/mqueue` settings, `RLIMIT_MSGQUEUE`, and effective uid values.

## Important APIs/Data Structures
- Tracks sysctl files for `msg_default`, `msgsize_default`, `msg_max`, and `msgsize_max`.
- Stores saved and current `RLIMIT_MSGQUEUE` plus saved/current sysctl values for restoration.
- Uses global `queue_path` and `mqd_t queue`.
- Helpers `test_queue()` and `test_queue_fail()` create queues and inspect resulting `mq_attr`.

## Control Flow
- `main()` normalizes the queue path, skips unless running as root, opens mqueue sysctl files, saves system state, and validates settings against rlimit.
- Test series 1 creates queues without an attr struct, checking whether default knobs exist, are honored, are clamped to maximums, and fail when defaults exceed rlimit.
- Test series 2 creates queues with explicit attrs that exceed rlimits or sysctl maximums as root and as euid 99.
- `shutdown()` restores sysctl values, closes/unlinks queues, and exits.

## Dependencies
- Requires POSIX mqueue support, writable `/proc/sys/fs/mqueue/*`, root, `setrlimit()`, `seteuid()`, and `kselftest.h`.
- Links against the realtime library through the Makefile.

## Integration Points
- Built by the mqueue Makefile as a generated kselftest program.
- Exercises kernel mqueue sysctl and rlimit behavior through the public libc mqueue API.

## Risks
- Modifies global mqueue sysctls and rlimits; restoration depends on orderly shutdown.
- Printed `PASS`/`FAIL` lines do not always translate into process failure except for fatal helper failures.
- Assumes euid 99 exists sufficiently for permission behavior testing.

## Test/Build Signals
- Skips when not root.
- Prints initial and adjusted system state plus PASS/FAIL messages for each scenario.
- Fatal failures call `shutdown()` with nonzero exit.
