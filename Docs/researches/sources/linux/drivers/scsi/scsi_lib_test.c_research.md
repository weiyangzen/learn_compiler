# Research: sources/linux/drivers/scsi/scsi_lib_test.c

## Purpose

`scsi_lib_test.c` contains KUnit tests for the passthrough retry policy helper in `scsi_lib.c`. It is included directly by `scsi_lib.c` when `CONFIG_SCSI_LIB_KUNIT_TEST` is enabled, allowing the tests to call the static `scsi_check_passthrough()` helper.

The tests focus on matching `struct scsi_failure` definitions against SCSI command results and sense data, including wildcard matching and retry limits.

## Important APIs and Data Structures

- `scsi_lib_test_check_passthough()` is the single KUnit case registered in the suite and calls the individual subtests.
- Subtests cover multiple sense entries, any sense, host-byte matches, any failure, any status, total retry limits, and mixed per-failure versus total retry limits.
- `struct scsi_failure` entries define result, sense key, ASC, ASCQ, allowed retry count, and internal retry counters.
- `struct scsi_failures` wraps the failure definition array and tracks `total_allowed` and `total_retries`.
- `scsi_build_sense()` builds synthetic sense data into a stack `struct scsi_cmnd`.
- `scsi_failures_reset_retries()` resets retry counters between scenarios.

Constants `SCSI_LIB_TEST_MAX_ALLOWED` and `SCSI_LIB_TEST_TOTAL_MAX_ALLOWED` define expected retry ceilings.

## Control Flow

Each subtest builds one or more failure definition arrays terminated by an all-zero entry, creates a minimal `struct scsi_cmnd` with a stack sense buffer, sets the command result or synthetic sense, and asserts the return from `scsi_check_passthrough()`.

The expected behavior is `-EAGAIN` when a failure definition matches and retry limits allow another attempt, or `0` when no retry should occur. Tests cover exact sense matches, wildcard ASC/ASCQ, wildcard sense, wildcard result, wildcard status, host-byte matching, missing matches, no failure array, success results, per-entry retry exhaustion, total retry exhaustion, and reset of retry counters.

At the bottom, a `kunit_case` array registers `scsi_lib_test_check_passthough`, and `kunit_test_suite()` registers the suite named `scsi_lib`.

## Dependencies

This file depends on KUnit, SCSI protocol constants, `struct scsi_cmnd`, `struct scsi_device`, and static helpers from `scsi_lib.c` because it is included into that file rather than compiled independently.

It also depends on `scsi_build_sense()` from `scsi_lib.c`, although direct inclusion means compile ordering matters.

## Integration Points

- `scsi_lib.c` includes this file under `#ifdef CONFIG_SCSI_LIB_KUNIT_TEST`.
- The tested logic is used by `scsi_execute_cmd()` to decide whether synchronous passthrough commands should be retried after specific failures.
- The test suite is discovered and run by the kernel KUnit framework.

## Risks

- The filename is included into a C file, so it is not an independent compilation unit. Static symbol visibility and helper availability depend on the include location in `scsi_lib.c`.
- The main test function name contains `passthough` rather than `passthrough`; changing it would only matter for internal consistency but could affect tooling that searches names.
- Tests use minimal stack `struct scsi_cmnd` instances, so they validate retry matching logic but not request lifecycle, DMA, queueing, or real command execution.
- Failure arrays are mutable because retry counters are updated in place; tests must reset counters before reusing definitions.

## Test/Build Signals

- Enable `CONFIG_SCSI_LIB_KUNIT_TEST` and run the KUnit suite named `scsi_lib`.
- Passing tests show that `scsi_check_passthrough()` respects exact and wildcard result matching, per-failure retry limits, total retry limits, and reset behavior.
- Build failures here often indicate signature or visibility changes in `scsi_check_passthrough()`, `scsi_build_sense()`, `struct scsi_failure`, or `struct scsi_failures`.
