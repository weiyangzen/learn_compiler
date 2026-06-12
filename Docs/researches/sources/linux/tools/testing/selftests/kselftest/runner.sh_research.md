# Research: sources/linux/tools/testing/selftests/kselftest/runner.sh

## Purpose

`runner.sh` runs one selftest directory's executables, applies per-test settings such as timeout, optional network namespace execution, and emits aggregated KTAP output for the kselftest framework.

## Important APIs and Data Structures

- Requires `BASE_DIR` so it can source `kselftest/ktap_helpers.sh`.
- Settings defaults include timeout and network namespace mode.
- `tap_prefix()` prefixes subprocess output via `prefix.pl` or `sed`.
- `tap_timeout()` wraps a command with timeout handling.
- `run_one()` executes a single test and maps exit status to KTAP pass/fail/skip.
- `in_netns()` and `run_in_netns()` handle namespace setup.
- `run_many()` iterates all requested tests.

## Control Flow

The runner sources KTAP helpers, loads optional directory settings, prints a plan, and calls `run_many()` over test entries. Each test is run directly or inside a network namespace, with stdout/stderr converted to TAP diagnostics and timeout enforcement applied. Exit code mapping follows kselftest conventions, and totals are printed at completion.

## Dependencies

It depends on `/bin/sh`, `BASE_DIR`, `ktap_helpers.sh`, `prefix.pl` or `sed`, timeout tooling, optional `ip`/network namespace support, test executables, and settings files produced by selftest make/install rules.

## Integration Points

This is a central kselftest execution component used by installed selftest collections. It consumes `TEST_PROGS`/generated file lists indirectly and produces KTAP consumed by automation.

## Risks

Output prefixing, timeout behavior, and namespace setup are cross-cutting; small changes can affect many tests. Missing `BASE_DIR` is fatal. Tests with unusual exit codes or long-running cleanup can be misclassified if runner mappings or timeouts are wrong.

## Test and Build Signals

Signals are correct KTAP plan/results for all tests in a directory, diagnostic output prefixed as comments, skip/fail/pass classification matching child statuses, and proper handling of timeout and network namespace settings.
