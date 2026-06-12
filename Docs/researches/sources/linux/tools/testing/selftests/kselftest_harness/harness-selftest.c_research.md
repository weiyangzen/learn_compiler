# Research: sources/linux/tools/testing/selftests/kselftest_harness/harness-selftest.c

## Purpose
`harness-selftest.c` is a deliberately mixed pass/fail/skip/timeout exerciser for `kselftest_harness.h`. Its value is not that all inner tests pass, but that the harness emits a stable transcript for success, failure, signals, fixture teardown, timeouts, and kselftest result-code paths.

## Important APIs/data structures
It uses `TEST`, `TEST_SIGNAL`, `FIXTURE`, `FIXTURE_SETUP`, `FIXTURE_TEARDOWN`, `FIXTURE_TEARDOWN_PARENT`, `TEST_F`, `TEST_F_TIMEOUT`, `ASSERT_EQ`, `EXPECT_EQ`, `TH_LOG`, and direct `ksft_test_result_*()` calls. Fixture structs carry a `pid_t testpid` to verify whether teardown runs in the same process or parent process. `test_helper()` demonstrates helper functions receiving `struct __test_metadata *`.

## Control flow
Standalone tests cover pass, fail, expected signal, and assertion-aborted paths. Fixture tests exercise setup, child teardown, parent teardown, setup failure, and timeout handling. Exit-code tests call `exit(KSFT_*)` directly. Result tests invoke low-level kselftest result helpers inside harness tests so the harness can validate illegal result accounting. `main()` disables core dumps through `prctl(PR_SET_DUMPABLE, 0)` and `setrlimit(RLIMIT_CORE, 0)`, then calls `test_harness_run()`.

## Dependencies
The file depends on `kselftest_harness.h`, `stdio.h`, `sys/resource.h`, and `sys/prctl.h`. It depends on signal delivery (`SIGUSR1`), process IDs, sleeping, exit codes, and the harness’s fork/timeout behavior.

## Integration points
The `kselftest_harness/Makefile` builds it as `TEST_GEN_PROGS_EXTENDED`; `harness-selftest.sh` runs it and compares stdout to `harness-selftest.expected`. `TH_LOG_STREAM` is forced to `stdout` so diagnostics are part of the diffable transcript.

## Risks
The source intentionally creates failing assertions, low-level ksft misuse, and a timeout; direct execution will not look like a simple passing unit test. Output stability depends on harness formatting, line numbers, signal handling, and process behavior. Changing test order or logging lines will require expected-output updates.

## Test/build signals
Compile success validates the public harness macros. Runtime success is mediated by `harness-selftest.sh` and the expected-output diff, not by the binary’s own raw exit status.
