# Research: sources/linux/tools/testing/selftests/kselftest_harness.h

## Purpose
`kselftest_harness.h` is a header-only C test framework for Linux selftests. It provides GoogleTest-like macros for standalone tests, fixture tests, expected signals, expected failures, filtering, TAP/kselftest result emission, per-test timeouts, and fixture setup/teardown isolation.

## Important APIs/data structures
Core public macros include `TEST`, `TEST_SIGNAL`, `FIXTURE`, `FIXTURE_SETUP`, `FIXTURE_TEARDOWN`, `FIXTURE_TEARDOWN_PARENT`, `FIXTURE_VARIANT`, `FIXTURE_VARIANT_ADD`, `TEST_F`, `TEST_F_SIGNAL`, `TEST_F_TIMEOUT`, `TEST_HARNESS_MAIN`, `XFAIL_ADD`, `SKIP`, `TH_LOG`, `ASSERT_*`, and `EXPECT_*`. The internal registry is built from `struct __fixture_metadata`, `struct __fixture_variant_metadata`, `struct __test_metadata`, `struct __test_xfail`, and shared `struct __test_results`. `__register_fixture()`, `__register_test()`, `__register_fixture_variant()`, and `__register_xfail()` are constructor-time registration hooks. `test_harness_run()` is the main execution entry point.

## Control flow
Test macros emit static wrapper functions plus constructor callbacks that append fixture and test metadata to linked lists. `test_harness_run()` validates CLI filters, counts selected tests, maps shared result storage, prints a kselftest plan, and runs each enabled fixture/variant/test tuple. `__run_test()` forks a child per test; fixture tests fork again inside their wrapper so setup, body, and child-side teardown can run isolated from the harness process. `__wait_for_test()` waits via `pidfd_open()` and `poll()`, kills timed-out process groups, and translates normal exit, expected signal, abort, skip, xpass, and xfail outcomes into kselftest result codes.

## Dependencies
The header depends on libc/POSIX process APIs, `mmap`, `fork`, `waitpid`, `poll`, `pidfd_open`, signals, and `kselftest.h` result helpers. It assumes compiler support for constructor priorities and GNU extensions. Assertions rely on C type inference via `__typeof__` and kselftest return codes such as `KSFT_PASS`, `KSFT_FAIL`, `KSFT_SKIP`, `KSFT_XPASS`, and `KSFT_XFAIL`.

## Integration points
Tests include this header and define macros before inclusion to tune behavior, such as `TH_LOG_STREAM` or `TH_LOG_ENABLED`. The harness exports `test_harness_run()` for explicit `main()` functions and `TEST_HARNESS_MAIN` for simple cases. Result output integrates with the standard selftests TAP/kselftest format via `ksft_print_header()`, `ksft_set_plan()`, `ksft_test_result_code()`, and `ksft_exit()`. CLI filters (`-t`, `-T`, `-f`, `-F`, `-v`, `-V`, `-r`) make it usable by selftest runners and direct developers.

## Risks
The framework is process-oriented and not thread-safe around assertion optional handlers. Constructor ordering varies by toolchain, so the code carries a detection mechanism; regressions here would reorder tests. Fixture teardown semantics depend on shared mappings and the `no_teardown` atomic flag, which are easy to break when changing setup/teardown wrappers. `pidfd_open` availability is required for waiting. Low-level `ksft_*` APIs used inside harness-managed tests can corrupt result accounting and are explicitly checked.

## Test/build signals
The companion `kselftest_harness/harness-selftest.c` and `harness-selftest.sh` validate expected output against `harness-selftest.expected`. A successful build only requires the header and libc, but runtime coverage requires fork, signals, timeouts, constructor registration, CLI filtering, and kselftest TAP output to behave consistently.
