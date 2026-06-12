# Research: sources/linux/scripts/kconfig/tests/err_recursive_dep/__init__.py

## Purpose
This test module verifies recursive dependencies are treated as fatal Kconfig errors.

## Important APIs/Data Structures
It has one `test(conf)` function and expected stderr artifact `expected_stderr`.

## Control Flow
The test invokes `conf.oldaskconfig()`, expects return code 1, and checks stderr contains the expected diagnostic text.

## Dependencies
It depends on the recursive dependency fixture and shared test harness.

## Integration Points
It validates parser finalization error handling through the normal `conf` executable.

## Risks
The exact exit code expectation is stricter than a generic nonzero check.

## Test/Build Signals
Pass signal is exit code 1 and expected stderr content.
