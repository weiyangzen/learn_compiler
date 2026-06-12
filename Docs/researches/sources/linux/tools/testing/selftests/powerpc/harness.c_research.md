# Research: sources/linux/tools/testing/selftests/powerpc/harness.c

## Purpose
Implements a fork-based PowerPC selftest harness with timeout handling and subunit-style result reporting.

## Important APIs/Data Structures
Defines `run_test`, `sig_handler`, `sig_action`, `test_harness_set_timeout`, and `test_harness`; uses `KILL_TIMEOUT`, configurable `timeout`, and subunit helpers.

## Control Flow
`test_harness` installs an alarm handler and calls `run_test`. `run_test` forks a child for the test function, waits with timeout handling, kills hung children, and maps exit/signal status to subunit success/failure/error output.

## Dependencies
Depends on signals, fork/wait, alarm, errno, subunit helpers, and declarations from `utils.h`.

## Integration Points
Linked into many PowerPC selftest binaries, including copyloops and benchmark/cache/DSCR tests.

## Risks
Fork isolation protects the parent but can hide shared-state side effects unless the child reports detail. Timeout values must be long enough for slow hardware.

## Test/Build Signals
Passing tests print subunit success through this harness. Hangs become timeout failures followed by forced child termination.
