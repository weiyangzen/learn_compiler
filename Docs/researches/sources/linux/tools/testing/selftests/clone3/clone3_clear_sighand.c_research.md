# Research: sources/linux/tools/testing/selftests/clone3/clone3_clear_sighand.c

## Purpose
This selftest validates `CLONE_CLEAR_SIGHAND` behavior for `clone3()`. It checks that `CLONE_CLEAR_SIGHAND` is rejected when combined with `CLONE_SIGHAND` and that a child created with `CLONE_CLEAR_SIGHAND` has user-installed signal handlers reset to defaults.

## Important APIs/Data Structures
The file defines `nop_handler()`, `wait_for_pid()`, and `test_clone3_clear_sighand()`. It uses `struct sigaction` and `struct __clone_args` from the shared clone3 header.

## Control Flow
`main()` sets a one-test kselftest plan and verifies clone3 support. The test first calls clone3 with mutually exclusive sighand flags and fails if it succeeds. It then installs handlers for `SIGUSR1` and `SIGUSR2`, clones with `CLONE_CLEAR_SIGHAND`, and the child verifies both handlers are `SIG_DFL`; the parent waits and reports pass.

## Dependencies
It depends on clone3 support, signal APIs, waitpid, `kselftest.h`, and `clone3_selftests.h`.

## Integration Points
This test is one of the clone3 `TEST_GEN_PROGS` and reuses the common syscall wrapper and support detection.

## Risks
Failure handling exits the whole test immediately, which is appropriate for a one-case binary. It only checks two signals, relying on them as representatives of installed handlers.

## Test/Build Signals
The single planned result passes when handlers are cleared in the child. Failures indicate invalid flag acceptance, clone failure, or inherited handlers not being reset.
