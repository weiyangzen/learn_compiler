# Research: sources/linux/tools/testing/selftests/arm64/fp/za-fork.c

## Purpose
C harness for the ZA fork test. It verifies the kernel's SME ZA state behavior when a process forks.

## Important APIs/Data Structures
Declares external assembly functions `fork_test()` and `verify_fork()`. `fork_test_c()` wraps the fork/wait sequence and maps child status to pass/fail. Uses kselftest helpers and Linux wait APIs.

## Control Flow
`main()` checks for SME support, sets a one-test plan, and runs `fork_test_c()`. The harness calls `fork_test()` to prepare ZA state, forks, runs `verify_fork()` in the child, and waits in the parent. A clean child exit status indicates success.

## Dependencies
Depends on `za-fork-asm.S`, SME-capable hardware/kernel, `<linux/sched.h>`, `<linux/wait.h>`, and `kselftest.h`.

## Integration Points
Reports a concise kselftest result for the lower-level assembly state check.

## Risks
Failure diagnostics are coarse because the assembly helper returns only status. Missing SME gating would be fatal, but the C entry point skips if SME is unavailable.

## Test/Build Signals
`EXPECTED_TESTS` is 1. Passing run emits one kselftest result and exits through `ksft_finished()`.
