# Research: sources/linux/scripts/kconfig/tests/err_repeated_inc/__init__.py

## Purpose
This module tests repeated inclusion detection.

## Important APIs/Data Structures
It defines one `test(conf)` using `expected_stderr`.

## Control Flow
The test runs `conf.oldaskconfig()`, expects a nonzero return, and checks stderr for the expected repeated include diagnostic.

## Dependencies
It depends on the local repeated include fixture files and the common harness.

## Integration Points
It validates include bookkeeping through the main Kconfig parser.

## Risks
The test is diagnostic-sensitive and can fail on wording changes even when behavior is correct.

## Test/Build Signals
Pass signal is nonzero exit plus stderr containing the expected artifact.
