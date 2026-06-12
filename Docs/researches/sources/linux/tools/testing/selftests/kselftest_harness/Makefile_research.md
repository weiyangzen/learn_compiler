# Research: sources/linux/tools/testing/selftests/kselftest_harness/Makefile

## Purpose
This Makefile wires the kselftest harness selftest into the Linux selftests build system. It builds the C selftest binary, runs a shell wrapper as the actual test program, and records an expected-output file as test data.

## Important APIs/data structures
The significant make variables are `TEST_GEN_PROGS_EXTENDED := harness-selftest`, `TEST_PROGS := harness-selftest.sh`, `TEST_FILES := harness-selftest.expected`, and `EXTRA_CLEAN := harness-selftest.seen`. It includes `../lib.mk`, which supplies the standard selftests rules for building, installing, cleaning, and running tests.

## Control flow
During build, `harness-selftest` is generated as an extended test program. During test execution, the selftests runner invokes `harness-selftest.sh`, not the binary directly. The wrapper captures binary output into `harness-selftest.seen` and diffs it against `harness-selftest.expected`. Cleaning removes the generated `.seen` file in addition to normal selftest outputs.

## Dependencies
The file depends on the parent selftests `lib.mk` and on local files `harness-selftest.c`, `harness-selftest.sh`, and `harness-selftest.expected`. It assumes the generic selftests machinery understands `TEST_GEN_PROGS_EXTENDED`, `TEST_PROGS`, `TEST_FILES`, and `EXTRA_CLEAN`.

## Integration points
This Makefile is discovered when the top-level selftests build descends into `kselftest_harness`. It integrates with install packaging through `TEST_FILES`, ensuring the expected-output fixture follows the shell runner.

## Risks
If `harness-selftest.expected` is not installed with the wrapper, runtime diffing fails. Marking the binary as extended means runners should not execute it directly; changing it to `TEST_GEN_PROGS` would alter observed behavior because the binary intentionally exits with failures in some subtests. The generated `harness-selftest.seen` path is relative to the run directory.

## Test/build signals
Build success is the `harness-selftest` binary. Runtime success is a zero exit from `harness-selftest.sh`, which implies binary output matched the checked-in expected transcript.
