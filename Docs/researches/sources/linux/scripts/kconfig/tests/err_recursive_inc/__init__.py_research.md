# Research: sources/linux/scripts/kconfig/tests/err_recursive_inc/__init__.py

## Purpose
This module tests that recursive Kconfig includes fail with an error message.

## Important APIs/Data Structures
It has one `test(conf)` function checking return status and `expected_stderr`.

## Control Flow
The test runs `conf.oldaskconfig()`, asserts the exit status is nonzero, and verifies stderr contains the expected include error.

## Dependencies
It depends on the local include-chain Kconfig files and shared harness.

## Integration Points
It validates source include handling through the standard parser path.

## Risks
The test accepts any nonzero exit, so it relies on stderr matching to ensure the right failure.

## Test/Build Signals
Pass signal is nonzero return plus expected stderr content.
